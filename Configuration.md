Configuring Whiskey is mostly done through your `whiskey.yml` file, or by modifying the `Whiskey.Context` object returned by `New-WhiskeyContext`.

However, Whiskey does have one environment variable you can use.

* `WHISKEY_DISABLE_ERROR_FORMAT`: when this environment variable exists, Whiskey will *not* use its custom error and exception formats, which override PowerShell's error/exception formats to display only an error's message and no stack trace information.