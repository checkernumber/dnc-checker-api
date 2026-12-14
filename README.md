# Do Not Call (DNC) Checker API | CheckNumber

CheckNumber checks a file of phone numbers against Do Not Call lists in the **United States, India and Vietnam**. The DNC result describes list membership. A negative result does not establish permission to contact someone.

[Product page](https://checknumber.ai/products/dnc-checker) · [API reference](https://docs.checknumber.ai/dnc-checker) · [Pricing](https://checknumber.ai/pricing)

## Prepare a file

Use a plain text file with one authorized phone number per line, including its country code. CheckNumber rejects a task containing numbers outside the three supported countries. Keep unsupported numbers separate before uploading.

## Read the result

The `dnc` task runs asynchronously. Wait for the task to reach `exported` before reading the CSV. This [fictional example](sample-result.csv) illustrates both outcomes.

| number | activated | Interpretation |
| --- | --- | --- |
| +12025550101 | yes | Listed. Suppress marketing calls and messages to this number. |
| +12025550102 | no | No listing reported. Keep existing opt-outs and check your own consent records. |

Treat a missing result as unresolved. Preserve the leading plus sign by importing the phone column as text. The task and download link expire 60 days after task creation.

## Avoid a common import error

For this product, `activated=yes` means **listed on a Do Not Call list**. Map it to your suppression field. Mapping it to a marketing opt-in field reverses the meaning of the result.

Use the [public API reference](https://docs.checknumber.ai/dnc-checker) for request examples, polling and error handling. Keep API keys, uploaded files and download links private.
