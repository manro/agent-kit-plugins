# Request and event-handler failures

Details for [React Architecture](../SKILL.md).

Example order. [Reporting (§§ 1–5)](error-reporting.md),
[API client (§ 6)](request-errors.md#6-the-api-client),
[Boundary (§ 7)](error-fallbacks.md#7-the-boundary),
[Failures outside render (§ 8)](request-errors.md#8-failures-outside-render),
[Fallbacks and layers (§§ 9–10)](error-fallbacks.md#9-error-kinds-and-fallbacks),
[Startup (§ 11)](error-startup.md), [Tests (§ 12)](error-tests.md).

## Contents

- [6. The API client](#6-the-api-client)
- [8. Failures outside render](#8-failures-outside-render)

## 6. The API client

```ts
// core/http/http-status.error.ts
/** The API answered with a status outside 2xx; `statusCode` says which. */
export default class HttpStatusError extends Error {
  override readonly name = "HttpStatusError";
  readonly #statusCode: number;

  constructor(message: string, { statusCode }: Readonly<{ statusCode: number }>) {
    super(message);
    this.#statusCode = statusCode;
  }

  get statusCode(): number {
    return this.#statusCode;
  }
}
```

```ts
// core/http/http-client.ts
import type ErrorReporter from "#web/core/errors/error-reporter.ts";
import type { Web } from "#web/index.ts";
import HttpStatusError from "#web/core/http/http-status.error.ts";

type RequestOptions = Readonly<{ signal?: AbortSignal | undefined }>;

// A status from here up is the server's failure; below it, an answer the caller handles.
const SERVER_ERROR_STATUS_CODE = 500;

/**
 * The app's one way to its API. Every endpoint goes through it, so an unexpected failure (the
 * server's error, a network that fails while online) is reported here once, whether the caller
 * then shows it inline or hands it to a boundary. A 4xx is an answer, such as not found, and a
 * cancelled request or one made offline is nobody's failure; neither is reported.
 */
export default class HttpClient {
  readonly #baseUrl: string;
  readonly #errorReporter: ErrorReporter;
  readonly #fetchResponse: typeof fetch;

  constructor({ baseUrl, errorReporter, fetchResponse }: Web.Core.Http.HttpClient.ConstructorDeps) {
    this.#baseUrl = baseUrl;
    this.#errorReporter = errorReporter;
    this.#fetchResponse = fetchResponse;
  }

  /** The answer's JSON, unchecked: the endpoint that asked parses it. */
  async readJson(endpointPath: string, { signal }: RequestOptions = {}): Promise<unknown> {
    const response = await this.#send(endpointPath, { signal });

    return response.json();
  }

  async #send(endpointPath: string, { signal }: RequestOptions): Promise<Response> {
    let response: Response;

    try {
      response = await this.#fetchResponse(`${this.#baseUrl}${endpointPath}`, {
        signal: signal ?? null
      });
    } catch (error) {
      if (signal?.aborted !== true && navigator.onLine) {
        this.#errorReporter.report(error, { source: "request" });
      }
      throw error;
    }

    if (!response.ok) {
      const error = new HttpStatusError(`${response.status} for ${endpointPath}`, {
        statusCode: response.status
      });

      if (response.status >= SERVER_ERROR_STATUS_CODE) {
        this.#errorReporter.report(error, { source: "request" });
      }
      throw error;
    }

    return response;
  }
}

declare module "@acme/app-web" {
  namespace Web.Core.Http.HttpClient {
    type INSTANCE = HttpClient;
    type ConstructorDeps = Readonly<{
      /** Where the API lives, such as `/api`. */
      baseUrl: string;
      errorReporter: ErrorReporter;
      fetchResponse: typeof fetch;
    }>;
  }
}
```

```ts
// core/http/http-client-context.ts
import { createContext } from "react";

import type HttpClient from "#web/core/http/http-client.ts";

/** The app's HttpClient, for the hooks that call an endpoint. */
export default createContext<HttpClient | null>(null);
```

```tsx
// core/http/useHttpClient.tsx
import { useContext } from "react";

import ContextMissingError from "#web/base/context-missing.error.ts";
import httpClientContext from "#web/core/http/http-client-context.ts";
import type HttpClient from "#web/core/http/http-client.ts";

export function useHttpClient(): HttpClient {
  const httpClient = useContext(httpClientContext);

  if (httpClient === null) {
    throw new ContextMissingError("useHttpClient ran outside the app's HTTP client provider");
  }

  return httpClient;
}
```

- **Most failures in production are requests**, and most of them are shown where they happened (a
  save that did not go through, a list that did not load), so no boundary ever sees them. The client
  every endpoint goes through reports them, once, whatever the caller does next.
- **What is reported is what nobody planned**: a 5xx, and a network failure while the browser is
  online. A 4xx is the API's answer, which the caller turns into what the person sees; a cancelled
  request and one made offline are no failure of the app's.
- **It reports and still throws.** The caller decides what the person sees; the reporter keeps the
  same error from going out again when a boundary catches it later.
- **Services reach hooks through contexts** that `App` provides, one per service, each read by a
  hook that throws when its provider is missing, as the router's does.

## 8. Failures outside render

```tsx
// base/useThrowToBoundary.tsx
import { useCallback, useState } from "react";

import { toError } from "#web/base/to-error.ts";

/**
 * Hands a failure from outside render (an awaited request, a callback) to the nearest error
 * boundary: the component throws it on its next render, where the boundary catches it.
 */
export const useThrowToBoundary = (): ((thrown: unknown) => void) => {
  const [error, setError] = useState<Error | null>(null);
  const throwToBoundary = useCallback((thrown: unknown) => setError(toError(thrown)), []);

  if (error !== null) {
    throw error;
  }

  return throwToBoundary;
};
```

```tsx
// app/pages/video/hooks/useVideoDetails.tsx
import { useEffect, useState } from "react";

import { useThrowToBoundary } from "#web/base/useThrowToBoundary.tsx";
import { useHttpClient } from "#web/core/http/useHttpClient.tsx";
import videoEndpoints, { type VideoDetails } from "#web/core/video/video-endpoints.ts";

/**
 * The video's details, without which the page shows nothing: a failed read goes to the page's
 * boundary, whose retry mounts the page again and reads again.
 */
export const useVideoDetails = (videoId: string): VideoDetails | null => {
  const [videoDetails, setVideoDetails] = useState<VideoDetails | null>(null);
  const httpClient = useHttpClient();
  const throwToBoundary = useThrowToBoundary();

  useEffect(() => {
    const abortController = new AbortController();

    videoEndpoints
      .readDetails(httpClient, videoId, { signal: abortController.signal })
      .then(setVideoDetails, (error: unknown) => {
        if (!abortController.signal.aborted) throwToBoundary(error);
      });

    return () => abortController.abort();
  }, [httpClient, videoId, throwToBoundary]);

  return videoDetails;
};
```

```ts
// base/context-missing.error.ts
/** A hook ran outside the provider of the context it reads: the tree is wired wrong. */
export default class ContextMissingError extends Error {
  override readonly name = "ContextMissingError";
}
```

```ts
// core/errors/error-reporter-context.ts
import { createContext } from "react";

import type ErrorReporter from "#web/core/errors/error-reporter.ts";

/** The app's ErrorReporter, for the hooks that report a failure they handle. */
export default createContext<ErrorReporter | null>(null);
```

```tsx
// core/errors/useErrorReporter.tsx
import { useContext } from "react";

import ContextMissingError from "#web/base/context-missing.error.ts";
import errorReporterContext from "#web/core/errors/error-reporter-context.ts";
import type ErrorReporter from "#web/core/errors/error-reporter.ts";

/** The app's reporter, for a hook that shows a failure itself and still wants it known. */
export function useErrorReporter(): ErrorReporter {
  const errorReporter = useContext(errorReporterContext);

  if (errorReporter === null) {
    throw new ContextMissingError("useErrorReporter ran outside the app's reporter provider");
  }

  return errorReporter;
}
```

```ts
// app/comp/player/media-playback.error.ts
/** The browser could not play a media source: a codec, a network, or a broken file. */
export default class MediaPlaybackError extends Error {
  override readonly name = "MediaPlaybackError";
}
```

```tsx
// app/comp/player/usePlaybackError.tsx
import type React from "react";
import { useCallback, useState } from "react";

import MediaPlaybackError from "#web/app/comp/player/media-playback.error.ts";
import { useErrorReporter } from "#web/core/errors/useErrorReporter.tsx";

type PlaybackError = Readonly<{
  playbackError: MediaPlaybackError | null;
  failPlayback: (event: React.SyntheticEvent<HTMLMediaElement>) => void;
}>;

/**
 * A playback failure, shown in the player's place, since the rest of the page still works, and
 * reported, since only the tracker tells which sources fail for whom.
 */
export const usePlaybackError = (): PlaybackError => {
  const errorReporter = useErrorReporter();
  const [playbackError, setPlaybackError] = useState<MediaPlaybackError | null>(null);

  const failPlayback = useCallback(
    (event: React.SyntheticEvent<HTMLMediaElement>) => {
      const { currentSrc, error: mediaError } = event.currentTarget;
      const reason = mediaError?.message || `code ${mediaError?.code ?? "unknown"}`;
      const error = new MediaPlaybackError(`${currentSrc}: ${reason}`);

      errorReporter.report(error, { source: "handled" });
      setPlaybackError(error);
    },
    [errorReporter]
  );

  return { playbackError, failPlayback };
};
```

```tsx
// app/comp/player/VideoPlayer.tsx
import type React from "react";

import { usePlaybackError } from "#web/app/comp/player/usePlaybackError.tsx";

type Props = Readonly<{ sourceUrl: string }>;

export const VideoPlayer: React.FC<Props> = ({ sourceUrl }) => {
  const { playbackError, failPlayback } = usePlaybackError();

  if (playbackError !== null) {
    return <p role="status">This video can't play here.</p>;
  }

  return <video src={sourceUrl} controls onError={failPlayback} />;
};

VideoPlayer.displayName = "VideoPlayer";
```

- **Without its data, the page has nothing to show**, so a failed read goes to the page's boundary,
  whose retry mounts the page again and reads again. See the
  [TanStack Query reset exception](error-startup.md#query-cache-reset). A failed save, a failed
  search, or a failed part of the page is state instead: the hook or the model holds the error, and
  the view shows it inline with its own retry ([§ State](../SKILL.md#state)).
- **The hand-over is state.** The hook stores the error and throws it on the next render, where the
  boundary can catch it; throwing inside the callback would reach the window, not the boundary.
- **A cancelled read is no failure.** The effect's cleanup aborts the read, and the rejection that
  follows is dropped.
- **A hook reports a failure it shows itself** when no request reported it: a media file that will
  not play, a worker that died, a browser feature that refused. The rest of the page keeps working,
  and the tracker learns which sources fail for whom.
