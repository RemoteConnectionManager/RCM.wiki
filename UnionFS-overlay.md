UnionFS-fuse command

ff1: home wm

ff2: home user

ff3: home wm+user

unionfs-fuse -o cow ./ff1=RO:./ff2=RW ./ff3
