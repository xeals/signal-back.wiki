### `signal-back` uses huge amounts of memory! I'm getting "out of memory" issues all the time!

This is known. It's being worked on.

### All my non-Latin characters are garbled!

If you're using Windows, this is probably because you've used the piping command (`> backup.xml`) instead of writing directly to the backup (`-o backup.xml`). The reason for this is that the Windows terminal doesn't correctly handle Unicode characters, so things get a bit messed up.

The solution is to either specify the output file with the `-o` flag, or use the `Out-File` Powershell cmdlet and specify the encoding (from [#28](https://github.com/xeals/signal-back/issues/28#issuecomment-414194227)):

```
.\signal-back_windows_amd64.exe format -f XML .\signal.backup | out-file "backup.xml" -encoding oem
```