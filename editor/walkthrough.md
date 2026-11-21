## Budget a log buffer during an error burst

Returns [important retained, ordinary retained, dropped, high-severity drops]. Use the plan to allocate slots in a host logger. Invalid arguments and nonfinite results return an empty vector.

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

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-raven)
