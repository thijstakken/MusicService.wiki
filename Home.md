Welcome to the MusicService wiki!

References:

This application has been built with YouTube-DL, check out the documentation here:
[youtube-dl docs](https://github.com/ytdl-org/youtube-dl/blob/master/README.md)

The most handy part of the documentation:
[developer instructions on youtube-dl](https://github.com/ytdl-org/youtube-dl/blob/master/README.md#developer-instructions)

Embedding youtube-dl docs:
[embedding youtube-dl](https://github.com/ytdl-org/youtube-dl/blob/master/README.md#embedding-youtube-dl)

All available command line options:
[parameters and options](https://github.com/ytdl-org/youtube-dl/blob/master/youtube_dl/YoutubeDL.py#L128-L278)

This is the PyPi package which is being imported:
[PyPi youtube_dl](https://pypi.org/project/youtube_dl/)

Youtube ondersteunt niet hoger dan 192kbps bitrate voor audio.
Ik heb in mijn script express bitrate uitgezet zodat er geen conversie plaatsvind.
Hierdoor download ie de muziek zoals t geupload is en dat scheelt weer een extra conversie die kwaliteit ten koste gaat.
Upscaling werkt niet, dus ik laat dat lekker automatisch bepalen door de kwaliteit van de upload en neem die gewoon over.
[upscaling is pointless](https://appuals.com/why-converting-youtube-to-320kbps-mp3-is-a-waste-of-time/#:~:text=For%20starters%2C%20Youtube%20does%20not,bitrate%20of%20around%20126%20kbps)

Adding thumbnail to the MP3 files:
[StackOverflow how to](https://stackoverflow.com/questions/38646886/embedding-thumbnail-to-mp3-with-youtube-dl-raise-exception)
After testing, I found that this adds on average about 0.1MB to each MP3 file.



