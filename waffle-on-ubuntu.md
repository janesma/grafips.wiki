Eero provided this helpful guide to installing waffle on ubuntu:

 Ubuntu 14.10 doesn't have Waffle, so I got sources from:
 	`http://packages.ubuntu.com/source/vivid/waffle`

 And then did the normal:

 	dpkg-source -x waffle_1.5.1-1.dsc
 	cd waffle-1.5.1/
 	dpkg-buildpackage -us -uc -b
 	cd ..
 	sudo dpkg -i libwaffle-dev_1.5.1-1_amd64.deb libwaffle-1-0_1.5.1-1_amd64.deb waffle-utils_1.5.1-1_amd64.deb
