# Build prerequisites

## Windows
* Git
* [Visual Studio 2015](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
  * You may also need [Microsoft Build Tools 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48159)
* Python 2.7
* Node 6

You must run the scripts below from a Visual Studio command prompt in the architecture you wish to build for.

## Linux
* yasm
* Node 6

Note that there is a [docker image](https://hub.docker.com/r/mossop/electron-build/) that entirely automates this process.

## OSX
* XCode
* yasm
* Node 6

# Updating to a newer electron

    git checkout tofino
    git fetch https://github.com/electron/electron.git
    git rebase v1.x.x
    script/update-ffmpeg.sh
    git status

At this point there may be files modified in `vendor/ffmpeg`. Inspect any added files for undesired codecs. Any files not needed for the build to complete should be removed. Once the build is completing commit the new ffmpeg code.

    git add vendor/ffmpeg
    FFMPEG_REVISION=`cat vendor/ffmpeg/FFMPEG_REVISION` git commit -m "Update to ffmpeg revision ${FFMPEG_REVISION}"

Force push the tofino branch back to github.

    git push -f origin tofino

# Building

Building all of the pieces is straightforward.  First checkout the `tofino` branch:

    git checkout tofino

Then run:

    python script/tofinobuild.py

Unfortunately the bootstrap process that Electron uses downloads a LOT of things and fails frequently. You have to start again if a download times out. If the build fails you can manually run the build script, look in the [tofinobuild.py code](https://github.com/mozilla/tofino-electron/blob/tofino/script/tofinobuild.py) to see what to do.

If you want to upload the results to S3 then you need to set `ELECTRON_S3_BUCKET`, `ELECTRON_S3_ACCESS_KEY` and `ELECTRON_S3_SECRET_KEY` environment variables and then run:

    python script/tofinoupload.py

This will upload to S3 into `mozilla/tofino-electron/<revision>`.