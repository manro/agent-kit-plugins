# Patterns and example

Details for [Code Standards](../SKILL.md).

## GoF patterns

A pattern names a shape the problem already has. Use one when the shape exists today — two backends
now, a tree now — not in anticipation of one.

| Pattern                 | Use when                                                         | TypeScript shape                                                                       |
| ----------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Strategy                | One job, several interchangeable algorithms or backends          | `interface Exporter { export(…) }` with one class per backend                          |
| Factory or registry     | Picking the right Strategy from a key or an input                | `ReadonlyMap<Kind, () => Exporter>` or a static `from(kind)`                           |
| Builder                 | Assembling a complex output in steps (XML part, query, report)   | Methods add parts and return `this`; `build()` returns the finished value              |
| Facade                  | Callers need one door into a subsystem of cooperating objects    | Class owning the subsystem; its methods are the only way in                            |
| Adapter                 | An external tool, CLI, SDK, or OS API must fit your interface    | Class implementing your interface, translating calls, data, and errors                 |
| Composite               | A tree of parts handled uniformly (shapes, AST, menus)           | `interface Node { render(): Out }` with leaf and container classes                     |
| Chain of Responsibility | The first handler that accepts an input wins                     | Ordered `Handler[]` with `getIsAccepting(x)` and `handle(x)`; the last is the fallback |
| Decorator               | Retry, caching, logging, or timing around an existing object     | Class implementing the same interface and holding the wrapped instance                 |
| Command                 | Operations to queue, log, preview as a dry run, or undo          | `{ readonly description: string; execute(): void }`                                    |
| State                   | Behaviour switches on a lifecycle state (ticket, upload, socket) | One class per state behind a shared interface; the context holds the current one       |
| Observer                | Several independent consumers react to one source                | The source extends `EventerBase<Listeners>`, per [§ Events](../SKILL.md#events)        |

Avoid Singleton for anything with state (pass the instance in), Service Locator (it hides
dependencies), and pattern stacks that outnumber the implementations (a factory building a builder
for the only strategy).

## Example

Strategy for interchangeable renderers, Adapter around the OS scripting host, composition throughout
— no base class:

```ts
interface ScriptRunner {
  run(script: string, argsList: readonly string[]): string;
}

type PdfPaths = Readonly<{ inputPath: string; outputPath: string }>;

interface PdfRenderer {
  readonly id: string;
  readonly isAvailable: boolean;
  render(paths: PdfPaths): void;
}

class OfficeAppRenderer implements PdfRenderer {
  readonly #officeApp: OfficeApp;
  readonly #scriptRunner: ScriptRunner;

  constructor({
    officeApp,
    scriptRunner
  }: Readonly<{ officeApp: OfficeApp; scriptRunner: ScriptRunner }>) {
    this.#officeApp = officeApp;
    this.#scriptRunner = scriptRunner;
  }

  get id(): string {
    return this.#officeApp.id;
  }

  get isAvailable(): boolean {
    return this.#officeApp.isInstalled;
  }

  render({ inputPath, outputPath }: PdfPaths): void {
    const stagedPath = this.#officeApp.stage(inputPath);

    this.#scriptRunner.run(this.#officeApp.exportScript, [stagedPath, outputPath]);
  }
}

class PdfExporter {
  readonly #renderersList: readonly PdfRenderer[];

  constructor({ renderersList }: Readonly<{ renderersList: readonly PdfRenderer[] }>) {
    this.#renderersList = renderersList;
  }

  export(paths: PdfPaths, preferredId?: string): string {
    const renderer = this.#renderersList.find(
      candidate => candidate.isAvailable && (!preferredId || candidate.id === preferredId)
    );

    if (!renderer) {
      throw new PdfRendererMissingError(preferredId);
    }

    renderer.render(paths);

    return renderer.id;
  }
}
```
