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


Audio kwaliteit
'format': 'bestaudio[asr<=44100]/best[asr<=44100]', de prio is links, de beste audio indien beschikbaar en anders de één na hoogste gaat ie downloaden op max 44100 hertz
De ASR is belangrijk voor de sample rate, deze mag niet boven de 44100 komen, want dan laden ze niet meer lekker in op de Pioneer CDJ'sample

De 'preferredquality': '192' staat uitgecomment. Omdat het niet relevant is om een bitrate te forceren. Door dat los te laten gebruikt het de sample rate van de orignele audio.
Daardoor blijft er meer kwaliteit overe omdat het weer een extra vrij nuttelose conversie scheelt. Het neemt nu gewoon de sample rate van de originele audio over.
https://www.h3xed.com/web-and-internet/youtube-audio-quality-bitrate-240p-360p-480p-720p-1080p


Eerst had ik URL lijsten ingebouwd in het script. Als ik daarnaar terug wil zag dat er zo uit:
Momenteel haalt hij namelijk de lijsten op uit een los .txt bestand.
#with youtube_dl.YoutubeDL(ydl_opts) as ydl:
#    ydl.download([
#        'https://www.youtube.com/playlist?list=PL3DmeHFMwRXKHcOxKxk6k4K1WpM-82irw', # Dubstep
#        #'https://www.youtube.com/playlist?list=PL3DmeHFMwRXK1fLTF0HqjbFqDfCFNOCIe', # Funky, Groove, Jackin House
#    ])


Met pipreqs --force heb ik de requirements.txt kunnen updaten met de juiste modules die in
het python script worden gebruikt... heel handig, en dit zou ik in de pipeline kunnen automatseren

# Er gaan fouten komen denk ik als ik een map zoals Soul|Funk etc... ga doen. want "|" tekens zijn niet beschikabaar op windows voor foldernamen



Dit zijn alle opties die ik in het batch script gebruiken, deze allemaal in de Python code ook als opties inzetten:
#youtube-dl 
# --no-cache-dir 
# --no-check-certificate 
# --download-archive downloaded.txt 
# --no-post-overwrites 
# -ciwx 
# --output "%cd%\Music\Dubstep\%%(title)s-%%(id)s.%%(ext)s" 
# -f bestaudio[asr=44100] 
# --extract-audio 
# --audio-format mp3 https://www.youtube.com/playlist?list=PL3DmeHFMwRXKHcOxKxk6k4K1WpM-82irw


playlists.txt met JSON doen? Een manier waarop je ook een titel of bescrijving aan de link kan toevoegen zodat je makkelijk ziet welke het is


Om het voor elkaar te krijgen dat ik enviroment variabelen van het OS oppak en in Python code als variabele kan gebruiken. Hiervoor heb ik dit gevolgd: https://able.bio/rhett/how-to-set-and-get-environment-variables-in-python--274rgt5#:~:text=To%20set%20and%20get%20environment%20variables%20in%20Python%20you%20can,Get%20environment%20variables%20USER%20%3D%20os.

 
To get ffmpeg on the image, I installed it on the image directly:
[ffmpeg for linux](https://www.tecmint.com/install-ffmpeg-in-linux/)
[ffmpeg source](https://launchpad.net/ubuntu/+source/ffmpeg)


Docker build and push task for DevOps pipeline:
[DevOps pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/build/docker?view=azure-devops)


Marketing tool
To find the best time to make a post on a certain subreddit:
https://www.delayforreddit.com/analysis/

General open source marketing tips:
https://opensource.guide/finding-users/

How to write a good readme file:
https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/

Similar projects to this one:
https://github.com/jely2002/youtube-dl-gui (good, maybe merge for more functions? Gui for this project and automation for the other?)
https://github.com/e-alfred/ocdownloader (plugin for nextcloud)
https://github.com/MrS0m30n3/youtube-dl-gui (old, not being maintained)
https://github.com/tubearchivist/tubearchivist (interesting)
