### Developer instructions 👩🏻‍💻👨🏻‍💻
System requirements: Have [Docker (Desktop or Engine)](https://www.docker.com/) installed on your system <br/>
Tech stack: 
1. Backend: [Python](https://www.python.org/)
2. Web framework: [Flask](https://flask.palletsprojects.com/en/3.0.x/)
3. Database: [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/en/3.1.x/)
4. [Docker](#docker)

5. [Youtube-DLP](#youtube-dlp)

6. [WebDAV](http://www.webdav.org/)
7. Using this for frontend [Bootstrap v5.3](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
8. For the icons, using [Bootstrap Icons 1.11.2](https://icons.getbootstrap.com/#install)
9. For the sheduler (schedules playlist downloads) [Schedule](https://github.com/dbader/schedule)

### General things
1. 🤠 Git clone the project with `git clone https://github.com/thijstakken/MusicService.git`
2. 🐛 [Pick a issue from the list or create a new issue and use that one](https://github.com/thijstakken/MusicService/issues)
3. 🐍 Start editing the code (Python)
4. 🏗 To build your new image, open a command line in the project folder and run `docker build -t musicservice:dev .`
5. 🧪 For testing with Nextcloud, just do `docker run -d -p 8080:80 nextcloud` to start a fresh Nextcloud environment. When started, go to `http://localhost:8080/` in some cases you have to replace `localhost` with your computers IP. <br/>

Use the [docker compose](docker-compose.yml) file or use this Docker run command, and change it to your needs to get started:
```
docker run \
 --name musicservice \
 --restart=no \
 -v config:/config \
 -v musiccache:/music \
 -e URL=https://demo1.nextcloud.com/remote.php/dav/files/wpS97kPjnDJo6gGQ/ \
 -e DIRECTORY= \
 -e USERNAME=wpS97kPjnDJo6gGQ \
 -e PASSWORD=demo \
 -e INTERVAL=0 \
musicservice:dev
```

6. 🎉 Create a branch and make your changes. When committing changes please use [Gitmoji](https://gitmoji.dev/) and [close the corresponding issue with "fixed"](https://github.com/gitbucket/gitbucket/wiki/How-to-Close-Reference-issues-and-pull-request) and the number of the issue `git commit -m ":bug: fixed #21 Your commit message"`
7. ⬆ Create a [pull request](https://github.com/thijstakken/MusicService/pulls)
8. 🚀 Wait for it to be reviewed and merged!

9. Cleaning up, or starting over with testing: <br>
- Delete the container with: `docker rm musicservice`
- Delete the config volume with: `docker volume rm config`
- Delete the musiccache volume with: `docker volume rm musiccache`


## Youtube-DLP
[youtube-dlp](https://github.com/yt-dlp/yt-dlp) [documentation](https://github.com/yt-dlp/yt-dlp/blob/master/README.md)
The most handy part of the documentation:
[developer instructions on youtube-dlp](https://github.com/yt-dlp/yt-dlp/blob/master/README.md#embedding-yt-dlp)

All available command line options (yt-dl original):
[parameters and options](https://github.com/ytdl-org/youtube-dl/blob/master/youtube_dl/YoutubeDL.py#L128-L278)

### bitrate
YouTube does not currently have support for higher then 192kbps bitrate audio.
This is way I've left out the explicit bitrate from the YT-DLP settings, this way, no conversion is being made to a higher pointless bitrate. It will just download the highest, original quality without making an extra conversion.
Upscaling does not make a hearable difference, and could, because of the extra conversion, even make the quality slightly worse.

[Why upscaling is pointless](https://appuals.com/why-converting-youtube-to-320kbps-mp3-is-a-waste-of-time/#:~:text=For%20starters%2C%20Youtube%20does%20not,bitrate%20of%20around%20126%20kbps)

### thumbnails
Adding thumbnail to the MP3 files:
[StackOverflow how to](https://stackoverflow.com/questions/38646886/embedding-thumbnail-to-mp3-with-youtube-dl-raise-exception)
After testing, I found that this adds on average about 0.1MB to each MP3 file.


### audio quality

'format': 'bestaudio[asr<=44100]/best[asr<=44100]', de prio is links, de beste audio indien beschikbaar en anders de één na hoogste gaat ie downloaden op max 44100 hertz
De ASR is belangrijk voor de sample rate, deze mag niet boven de 44100 komen, want dan laden ze niet meer lekker in op de Pioneer CDJ'sample

De 'preferredquality': '192' staat uitgecomment. Omdat het niet relevant is om een bitrate te forceren. Door dat los te laten gebruikt het de sample rate van de orignele audio.
Daardoor blijft er meer kwaliteit overe omdat het weer een extra vrij nuttelose conversie scheelt. Het neemt nu gewoon de sample rate van de originele audio over.
https://www.h3xed.com/web-and-internet/youtube-audio-quality-bitrate-240p-360p-480p-720p-1080p


### test to run still
Er gaan fouten komen denk ik als ik een map zoals Soul|Funk etc... ga doen. want "|" tekens zijn niet beschikabaar op windows voor foldernamen


## Environment variables

Om het voor elkaar te krijgen dat ik enviroment variabelen van het OS oppak en in Python code als variabele kan gebruiken. Hiervoor heb ik dit gevolgd: https://able.bio/rhett/how-to-set-and-get-environment-variables-in-python--274rgt5#:~:text=To%20set%20and%20get%20environment%20variables%20in%20Python%20you%20can,Get%20environment%20variables%20USER%20%3D%20os.


## Docker
[Docker](https://www.docker.com/)


To get ffmpeg on the image, I installed it on the image directly:
[ffmpeg for linux](https://www.tecmint.com/install-ffmpeg-in-linux/)
[ffmpeg source](https://launchpad.net/ubuntu/+source/ffmpeg)


Docker build and push task for DevOps pipeline:
[DevOps pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/tasks/build/docker?view=azure-devops)
