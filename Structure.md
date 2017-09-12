# SuperFileSystem Structure

## Structure On Disk

__Note: The offset in sectors is displayed in parentheses__

- 1st sector contains the [SFS_MBR](#sfs_mbr) header and potentially boot code
- The following sectors are the tracking sectors. ([SFS_MBR](#sfs_mbr)::ReservedSectors)
- Next up data [clusters](#cluster). ([SFS_MBR](#sfs_mbr)::ReservedSectors + [SFS_MBR](#sfs_mbr)::TrackingSectors)
- The first [cluster](#cluster) is the root folder. ([SFS_MBR](#sfs_mbr)::ReservedSectors + [SFS_MBR](#sfs_mbr)::TrackingSectors)
- The second [cluster](#cluster) is the root string cluster. ([SFS_MBR](#sfs_mbr)::ReservedSectors + [SFS_MBR](#sfs_mbr)::TrackingSectors + [SFS_MBR](#sfs_mbr)::ClusterSize * [SFS_MBR](#sfs_mbr)::SectorSize)

## <a name="cluster"></a>Clusters

A cluster is a group of sectors, defined in [SFS_MBR](#sfs_mbr)::ClusterSize. The last 8 bytes of a cluster will contain the next cluster index, when something requires more than one cluster.



A cluster has (([SFS_MBR](#sfs_mbr)::ClusterSize * [SFS_MBR](#sfs_mbr)::SectorSize) - 8) bytes available for usage.

## Tracking

Tracking of all the [clusters](#cluster) is done with sectors. Too minimize wasted space each byte in a sector can track one [clusters](#cluster), a 512 byte sector can then track 4096 [clusters](#cluster). Which makes it somewhat compact compared to only using each byte, reducing the capacity of one sector by 8.

## Files And Folders

Files and folders are represented by the [SFS_FILE_ENTRY](#sfs_entry) struct and are stored in the data [clusters](#cluster). The root directory is the first data [cluster](#cluster), once it's full more [clusters](#cluster) will be allocated.

File and folder descriptors located in the root folder will reside in those [clusters](#cluster). 


## Structs

### <a name="sfs_mbr"/>SFS_MBR:

	struct SFS_MBR { //Size: 45
		byte	Reserved0[3];
		word	ID; 
		word	Version;
		word	Reserved1;
		byte	VolumeLable[16];
		byte	ReservedSectors;
		word	SectorSize; 
		byte	ClusterSize;
		qword	TrackingSectors;
		qword	DataSectors; 
	};

__Description:__

- Reserved0: isn't part of the actual header, if boot code exists it will contain the first instructions.
- ID: ID is an id to verify that the volume is a SFS volume. ID should be 0xFF22.
- Version: is the current version of the SFS.
- Reserved1: is reserved for future use and should be 0xFFFF.
- VolumeLabel: is the name of the volume.
- ReservedSectors: is the amount of sectors to be reserved for boot code, minimum 1 to hold the SFS_MBR.
- SectorSize: is the size of one sector in bytes.
- ClusterSize: is the size of one cluster in sectors.
- TrackingSectors: is the annount of sectors used to tracking clusters.
- DataSectors: is the remaining sectors


### <a name="sfs_entry"/>SFS_FILE_ENTRY:

	struct SFS_FILE_ENTRY { //size: 34
		SFS_FILE_TYPE	Type; 
		qword			Reserved;
		SFS_STRING		Name; 
		SFS_DATE_TIME	Date; 
		qword			Size; 
		qword			LBA;
	};

__Description:__

- Type: the type of descriptor this is, can be any value defined in [SFS_FILE_TYPE](#sfs_file_type).
- Reserved: reserved for future use.
- Name: the name of the descriptor. See [SFS_STRING](#sfs_string) for more info.
- Date: of creation. See [SFS_DATE_TIME](#sfs_date).
- Size: size of the file
- LBA: the first cluster contining data. If Type is [SFS_FILE_TYPE_FILE](#sfs_file_type) LBA will point to the contents of the file. Else if it's [SFS_FILE_TYPE_FOLDER](#sfs_file_type) LBA will point to the cluster that will contain the folders data(more files and folders)


### <a name="sfs_file_type"/>SFS_FILE_TYPE:

	enum SFS_FILE_TYPE : byte {
		SFS_FILE_TYPE_UNUSED,
		SFS_FILE_TYPE_FILE,
		SFS_FILE_TYPE_FOLDER
	};

### <a name="sfs_date"/>SFS_DATE_TIME:

	struct SFS_DATE_TIME { //size: 4
		word Time;
		word Date;
	};

__Description:__

- Time: 
- - Bits 0-5: Minutes.
- - Bits 6-10: Hours.
- - Bits 11-15: Day.
- Date: 
- - Bits 0-11: Year.
- - Bits 12-15: Month.


### <a name="sfs_string"/>SFS_STRING:

	struct SFS_STRING { //size: 5
		dword Index; 
		byte  Size; 
	};

__Description:__

- Index: in the string cluster where it's located.
- Size: length of the string.

Index 0 starts in the first string cluster. Each string index is 255 bytes.