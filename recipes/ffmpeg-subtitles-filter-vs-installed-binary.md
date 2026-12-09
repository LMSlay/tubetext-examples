# Check the FFmpeg build before regenerating subtitles for burn-in

If an existing SRT plays in an editor but a worker reports “No such filter: subtitles,” check the FFmpeg executable used by that worker. A working subtitle file and an installed FFmpeg binary do not prove that the binary includes the burn-in filter.

1. Find the executable path from the failed render or the worker configuration. Use that exact executable for the checks below; a shell on your laptop might find a different build.
2. List its filters with `ffmpeg -filters` and look for the exact name `subtitles`. Check its available options with `ffmpeg -h filter=subtitles`. FFmpeg’s [filter documentation](https://ffmpeg.org/ffmpeg-filters.html#subtitles) explains the libass requirement. The separately named `ass` filter takes ASS files, so don't substitute it for an SRT input.
3. If the filter exists, try a single known-good caption with the same output settings in a preview. If the small test renders but the original fails, check the original file path, format, and the fonts available to the worker. If a preview shows boxes instead of Chinese characters, check the font rather than rerunning speech recognition.

**Example:** The editor and worker report the same FFmpeg version. Filter help works in the editor’s bundle but the worker does not list `subtitles`. Fix the rendering environment first; the same SRT can be reused. When delivery requires selectable captions instead, confirm the player supports that track; don't burn a second copy into the pixels.

See [FFmpeg’s command-line reference](https://ffmpeg.org/ffmpeg.html). This example describes expected checks; no worker or render was run for it.
