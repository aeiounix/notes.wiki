`du -sch .[!.]* * | sort -h`

`date +%F`

`rsync --bwlimit=(kb/second) source dest`

strip version numbers (and some use flags inadvertently) from /etc/portage/package.use
`:%s/-[0-9].*\s/ /`
