net-p2p/filetransferdaemon is a web based service that allows you to let your B3 download large files or torrents, or use its dropbox-like CGI method to upload files from anywhere on the internet to your B3.

### USE flags
* apache2: required if you want to enable the upload feature  (default: disabled)
* upload: adds the upload feature that allows you to transfer large files from a remote client to your B3 (default: enabled)
* libtorrent: adds support for downloading torrents (default: enabled)
* systemd:  (default: disabled)