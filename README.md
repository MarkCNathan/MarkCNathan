I maintain [Benchplot](https://github.com/MarkCNathan/benchplot), a browser notebook for physics labs. It works offline and lets you check a straight-line fit against each measurement.

## Which timing would you repeat?

In this simulated pendulum experiment, ten swings take **10 s at 25 cm**, **21 s at 100 cm** and **30 s at 225 cm**. The line fits almost perfectly. Look at what it misses.

[![Residuals of squared period against pendulum length. At 25, 100 and 225 cm the residuals are −0.167, +0.268 and −0.100 s². The fit has R² = 0.99659. Open these readings in Benchplot.](pendulum.svg)](https://markcnathan.github.io/benchplot/#timing=210)

<details>
<summary>Check the calculation</summary>

The **100 cm** reading is worth repeating first. The measured T² is (21 s ÷ 10)² = 4.41 s². The line predicts 4.142 s². That gap of +0.268 s² is the largest of the three. Check the length and swing count before blaming the stopwatch.

</details>

[Try the timing lab](https://markcnathan.github.io/benchplot/labs/timing.html) · [Classroom kits](https://github.com/MarkCNathan/benchplot/tree/main/docs/classroom) · [Download offline](https://github.com/MarkCNathan/benchplot/releases/latest) · [Open issues](https://github.com/MarkCNathan/benchplot/issues)

## Contributions to other projects

- **TraceLens** · A fictional device-to-dashboard event stream and a replay check for integration testing. [Merged example](https://github.com/LeORM96/TraceLens/pull/3)
- **runDelta** · A Markdown report warning for incomplete or mismatched comparison data. [Merged fix](https://github.com/adityaprasad-01/runDelta/pull/24)

## Help improve Benchplot

- **Screen reader users** · [Can you tell two overlapping measurements apart?](https://github.com/MarkCNathan/benchplot/issues/25) Try four simulated readings and share what your reader announces.
- **Physics** · Compare stopwatch precision for 10 and 20 swings using simulated readings. [Open calculation task](https://github.com/MarkCNathan/benchplot/issues/26)
- **Spreadsheet testing** · Try the [simulated decimal-comma example](https://github.com/MarkCNathan/benchplot#copying-from-a-spreadsheet-with-decimal-commas) in your spreadsheet. The expected slope is 2.25. If you get a different result, [report the steps](https://github.com/MarkCNathan/benchplot/issues/new?template=observation.md) with the spreadsheet app and browser you used. Please leave out personal data.

I use OpenAI Codex to help build, document and test Benchplot and to prepare open-source patches and examples.
