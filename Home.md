Welcome to the peak-sounds wiki!

1. get movie `.mkv` files (make sure they have subtitles track)

2. extract subtitle file from mkv

`ffmpeg -i MOVIE_FILE.mkv subs-EP_NUMBER.srt`

3. Use [Aegisub](https://stackoverflow.com/questions/25870169/how-to-set-background-to-subtitle-in-ffmpeg) to change the styling to 'Peaks' and export `.ass` file

4. Create the frames.

`python make_screenshots.py EP_NUMBER`

5. Put the images into the right folder

6. Sync the images

`rsync -av --delete image-list.json kraykray@kraykray.dreamhosters.com:~/Peaks`

7. Generate new image list

`ssh kraykray.dreamhosters.com -lkraykray`

`python make-image-list.py`