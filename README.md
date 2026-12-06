## examples

Command line:

```shell
# Cookies is the netscape cookies text file
# got from chrome `Get cookies.txt LOCALLY` extension for example

# download from url
python script.py --cookies cookies.txt --url www.instagram.com/p/abc -o ./download/
# read from input.txt, each line is a instagram post url and download medias to ./download/
python script.py --cookies cookies.txt -i input.txt -o ./download/
# download story from url to ./download/
python -i script.py --cookies cookies -s <story url> -o ./download/
# store each link saved in the collection "download" into file "links.txt" and
# unsave each saved items. Later use the first example command to download
# the media
python -i script.py --cookies cookies.txt -c "download" --download_links "links.txt" --unsave
```

Run web GUI:

```shell
# default at 127.0.0.1:5000
python app.py
```

## requirements

- [argparseui](https://github.com/enhoshen/argparseui)
- `instagrapi`
- `Flask`
- `gallery-dl`
- `yt-dlp`

## Notes

- Don't escape space in GUI text input box like in cli.
  EX: `python -o /mnt/c/New\ Folder` the `/mnt/c/New\ Folder` becomes
  `/mnt/c/New Folder` in the `Output Directory` input box in the
  web GUI.
