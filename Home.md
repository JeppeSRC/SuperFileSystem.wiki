# SuperFileSystem (SFS)

SuperFileSystem is a simple file system.

Current Version: `0x0001`

## Reference:
* [[Format Structure|Structure]]
* [[Library|Functions]]


## Usage:

You can use the SFS program to format and write to a SFS volume or use the library to implement it where ever you'd like.

### SFS Program:

To open a volume on a file or drive run SFS with the filename or physical drive name:

`sfs.exe test.hdd`

Writing:

`write d=<destination path in volume> f=<source file to write>`

write has 2 extra options `-o` and `-b`:

- `-o` will enable overwriting if a file with the same name already exists.
- `-b` will write code to the MBR(boot sector). The file must be <= to the size of one sector(usually 512 Bytes) plus any reserved sectors. Data written to the boot sector must reserve 42 Bytes for the SFS_MBR header or else some of the contents will be overwritten by the SFS_MBR. `-o` and `d=` will be ignored of `-b` is specified.

Deleting:
	
`delete d=<filename>` 

dank



<a name="dank"/>Dank: