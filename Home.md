# Welcome to the OSGeoLive-doc Japan wiki!

## Setup

### Git

Clone & remote setting:
```bash
$ git clone git@github.com:OSGeo-jp/OSGeoLive-doc.git OSGeoLive-doc-jp
$ cd OSGeoLive-doc-jp
$ git remote -v
$ git remote add OSGeo git@github.com:OSGeo/OSGeoLive-doc.git
```

Memo: Sync upstream (OSGeo) repo:
```bash
$ cd /path/to/OSGeoLive-doc-jp
$ git checkout master
$ git pull
$ git pull OSGeo master
$ git push
$ git checkout master_ja
$ git merge master
$ git push
```

## Installation (macOS + Homebrew environment)

Homebrew & CPAN packages:
```bash
$ brew install python3
$ brew install perl
$ brew install cpanminus
$ cpanm Text::SimpleTable::AutoWidth
```

Python packages:
```bash
$ cd /path/to/OSGeoLive-doc-jp
$ python3 -m venv py-env
$ source py-env/bin/activate
$ pip install -r requirements.txt
```

Transifex setting:
Generate API token from https://www.transifex.com/user/settings/api/
```bash
$ cd /path/to/OSGeoLive-doc-jp
$ source py-env/bin/activate
$ tx config
tx INFO: No credentials file was found at /Users/(username)/.transifexrc.
tx INFO: Created /Users/(username)/.transifexrc 
[?] Enter your api token:
Verifying token...
tx INFO: Updating /Users/(username)/.transifexrc file...
:
[?] Enter the path to your local source file:
# Stop by pressing Ctrl+C
```

## Build

```bash
$ cd /path/to/OSGeoLive-doc-jp
$ source py-env/bin/activate
$ git checkout master_ja
$ mkdir build
$ cd build
$ cmake -DHTML=ON -DJA=ON ..
$ make
# Then open "./doc/_build/html/ja/index.html"
```

## Fetch/Push latest Japanese *.po files

※OSGeoLiveアップストリーム側では、各言語のpoファイルは
翻訳率100%のものしかコミットされないため、別途最新を取得
```bash
$ cd /path/to/OSGeoLive-doc-jp
$ source py-env/bin/activate
$ git checkout master_ja
$ git pull
$ git checkout ja_all_po_files
$ git merge master_ja
$ tx status
$ tx pull -l ja -f
$ git add locale/ja/LC_MESSAGES
$ git commit -m "added/updated yyyy/mm/dd ja all po files"
$ git push origin ja_all_po_files
```