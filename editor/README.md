# Blyx Raven

Budget a bounded log buffer while preserving higher-severity events first.

This extension includes the Blyx Raven 0.1.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Run in the editor

1. Open an empty file named `raven-demo.blyx`.
2. Type `blyx-raven-demo` and select **Raven — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
2
0
3
1
```

## Use Raven in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/raven`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-raven-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-raven-starter-0.1.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/raven) · [Framework source](https://github.com/Rahulchaube1/blyx-raven/tree/05d73386d29e1d799c458ba47afdfadaa9288b61) · [Report an issue](https://github.com/Rahulchaube1/blyx-raven/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
