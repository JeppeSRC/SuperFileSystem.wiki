# Library Reference



## Open And Close

Open and closing a volume is done by calling [LoadDisk](#load) and [CloseDisk](#close). [LoadDisk](#load) will return a [SFS_VOLUME](#sfs_volume) class which can be used to access the volume.

## Functions

- [IsFormatted](#is_formatted)
- [Format](#format)
- [AllocateCluster](#allocate_cluster)
- [FreeCluster](#free_cluster)
- [CreateString](#create_string)
- [FreeString](#free_string)
- [GetString](#get_string)
- [GetFolderRecursive](#get_folder_recursive)
- [GetFolder](#get_folder)
- [CreateFolder](#create_folder)
- [FindFile](#find_file)
- [WriteBootCode](#write_boot_code)
- [WriteFile](#write_file)
- [ReadFile](#read_file)
- [DeleteFile](#delete_file)
- [DeleteFolder](#delete_folder)
- [ReadSector](#read_sector)
- [ReadCluster](#read_cluster)
- [WriteSector](#write_sector)
- [WriteCluster](#write_cluster)
- [GetClusterSizeInBytes](#get_cluster_size_in_bytes)
- [GetEntriesInCluster](#get_entries_in_cluster)

---

### <a name="is_formatted"/>IsFormatted:

__Declaration:__ `bool IsFormatted() const;`

__Parameters:__

- None

__Description:__

Returns true if volume is formatted otherwise false.

## <a name="format"/>Format:

__Declaration:__ `void Format(const char* volume_label, byte cluser_size, byte reserved_sectors);`

__Parameters:__

- _volume_label:_ Name of the to be formatted volume.
- _cluster_size:_ Size of one [[cluster|Structure#cluster]] in sectors.
- _reserved_sectors:_ How many sectors to be reserved and to not be part of the volume.

__Description:__

Formats a volume.

### <a name="allocate_cluster"/>AllocateCluster:

__Declaration:__ `qword AllocateCluster(bool setNull = false) const;`

__Parameters:__

- _setNull:_ If true the newly allocated [[cluster|Structure#cluster]] will be set to 0, removing any previous data.

__Description:__

Allocates a new [[cluster|Structure#cluster]], and marks it as used in the tracking sectors.

Returns the [[index|Structure#cluster]] of the new cluster.

### <a name="free_cluster"/>FreeCluster:

__Declaration:__ `void  FreeCluster(qword lba) const;`

__Parameters:__

- _lba:_ The [[index|Structure#cluster]] of the [[cluster|Structure#cluster]] to be freed.

__Description:__

Frees a [[cluster|Structure#cluster]] and marks it as available in the tracking sectors.

### <a name="create_string"/>CreateString:

__Declaration:__ `SFS_STRING CreateString(const char* string) const;`

__Parameters:__

- _string:_ The content to populate the new string with.

__Description:__

Creates a new string to be used by descriptors in the volume.

Returns a [[SFS_STRING|Structure#sfs_string]] struct.

### <a name="free_string"/>FreeString:

__Declaration:__ `void FreeString(const SFS_STRING& str) const;`

__Parameters:__

- _str:_ The string to free

__Description:__

Frees a string

### <a name="get_string"/>GetString:

__Declaration:__ `char* GetString(const SFS_STRING& str) const;`

__Parameters:__

- _str:_ The string to get from the volume.

__Description:__

Returns a pointer to the string, which may or may not be null terminated.

### <a name="get_folder_recursive"/>GetFolderRecursive:

__Declaration:__ `qword GetFolderRecursive(const char* path, qword parentLBA = 0, bool create = false) const;`

__Parameters:__

- _path:_ The path to get.
- _parentLBA:_ The [[cluster index|Structure#cluster]] of the parent folder.
- _create:_ If true, will create the folder if it's not found.

__Description:__

Returns the [[cluster index|Structure#cluster]] of the path relative to the parentLBA. It does this by calling [GetFolder](#get_folder) repetedly. If parentLBA is 0(root folder) then path is the absolute path, from the root folder to the destination folder. 

### <a name="get_folder"/>GetFolder:

__Declaration:__ `qword GetFolder(const char* name, qword parentLBA, bool create = false) const;`

__Parameters:__

- _name:_ Name of the folder to be returned.
- _parentLBA:_ The [[cluster index|Structure#cluster]] of the parent folder.
- _create:_ If true, will create the folder if it's not found.

__Description:__

Returns the [[cluster index|Structure#cluster]] of the folder. Unlike [GetFolderRecursive](#get_folder_recursive) GetFolder only gets the folder specified by _name_ in the parent folder specified with _parentLBA_.

### <a name="create_folder"/>CreateFolder:

__Declaration:__ `qword CreateFolder(const char* path, qword parentLBA = SFS_CLUSTER_DATA) const;`

__Parameters:__

- _path:_ The path to the folder.
- _parentLBA:_ The [[cluster index|Structure#cluster]] of the parent folder.

__Description:__

Returns the [[cluster index|Structure#cluster]] of the newly created folder. _path_ is relative to _parentLBA_.

### <a name="find_file"/>FindFile:

__Declartaion:__ `SFS_FILE_ENTRY* FindFile(qword folderCluster, const char* name, qword* lba, bool create = false) const;`

__Parameters:__ 

- _folderCluster:_ The [[cluster index|Structure#cluster]] of folder to search for the file.
- _name:_ Name of the file to be found.
- _create:_ If true, will create a new file of the one is not found.

__Description:__

Returns the [[SFS_FILE_ENTRY|Structure#sfs_entry]] associated with the file specified in _name_. If _create_ is false and no file is found nullptr will be returned.

### <a name="write_boot_code"/>WriteBootCode:

__Declaration:__ `dword WriteBootCode(byte* data, dword size) const;`

__Parameters:__

- _data:_ Pointer to the boot code.
- _size:_ Size of the data.

__Description:__

Writes the code to the mbr. The code must reserve space for the [[SFS_MBR|Structure#sfs_mbr]]. If size > ([[SFS_MBR|Structure#sfs_mbr]]::ReservedSectors * [[SFS_MBR|Structure#sfs_mbr]]::SectorSize) an [error code](#error) will be returned.

### <a name="write_file"/>WriteFile:

__Declaration:__ `dword WriteFile(const char* path, qword size, const void* data, dword attributes) const;`

__Paramters:__

- _path:_ Path to the file.
- _size:_ Size of the file.
- _data:_ Pointer to the data.
- _attributes:_ Additional [attributes](#attributes).

__Description:__

Writes a file to the _path_. If _data_ is nullptr an [error code](#error) will be returned. If the file already exist [error](#error) will be returned, unless _attributes_ contains [SFS_ATTR_OVERWRITE](#attributes).

### <a name="read_file"/>ReadFile:

__Declaration:__ `dword ReadFile(const char* path, qword* size, void** data) const;`

__Parameters:__ 

- _path:_ Path to file.
- _size:_ Will be set to the size of the file.
- _data:_ Pointer to a pointer which will be allocated to the size of the file.

__Description:__

Reads the file. Returns [SFS_ERROR_INVALID_PATH](#error) if the file doesn't exist. If _data_ is nullptr an [error](#error) will be returned, but the size of the file will be size in _size_.

### <a name="delete_file"/>DeleteFile:

__Declaration:__ dword DeleteFile(const char* path, qword parentFolder = SFS_CLUSTER_DATA);`

__Parameters:__

- _path:_ Path to the file.
- _parentFolder:_ [[Cluster index|Structure#cluster]] of the parentFolder.

__Description:__

Deletes a file, returns [SFS_ERROR_INVALID_PATH](#error) if file doesn't exist.

_path_ is relative to _parentFolder_.

### <a name="delete_folder"/>DeleteFolder:

__NOT IMPLEMENTED__

### <a name="read_sector"/>ReadSector:

__Declaration:__ `void ReadSector(qword offset, qword size, void* data) const;`

__Parameters:__

- _offset:_ Offset in sectors.
- _size:_ Size in sectors.
- _data:_ Pointer to location where the sectors will be written.

__Description:__

Reads _size_ amount of sectors into _data_.

### <a name="read_cluster"/>ReadCluster:

__Declaration:__ `void ReadCluster(qword offset, qword size, void* data) const;`

__Parameters:__

- _offset:_ Offset in [[clusters|Structure#cluster]], starting from [[cluster index|Structure#cluster]] 0.
- _size:_ Size in [[clusters|Structure#cluster]]
- _data:_ Pointer to location where the [[cluster(s)|Structure#cluster]] will be written.

__Description:__

Reads _size_ amount of [[clusters|Structure#cluster]] into _data_.

### <a name="write_sector"/>WriteSector:

__Declaration:__ `void WriteSector(qword offset, qword size, void* data) const;`

__Parameters:__

- _offset:_ Offset in sectors.
- _size:_ Size in sectors.
- _data:_ Pointer to data.

__Description:__

Writes _size_ amount of sectors from _data_.

### <a name="write_cluster"/>WriteCluster:

__Declaration:__ `void WriteCluster(qword offset, qword size, void* data) const;`

__Parameters:__

- _offset:_ Offset in [[clusters|Structure#cluster]], starting from [[cluster index|Structure#cluster]] 0.
- _size:_ Size in [[clusters|Structure#cluster]]
- _data:_ Pointer to data.

__Description:__

Writes _size_ amount of [[clusters|Structure#cluster]] from _data_.

### <a name="get_cluster_size_in_bytes"/>GetClusterSizeInBytes:

__Declaration:__ `qword GetClusterSizeInBytes() const;`

__Parameters:__

- None

__Description:__

Returns the amount of available data in a [[cluster|Structure#cluster]].

### <a name="get_entries_in_cluster"/>GetEntriesInCluster:

__Declaration:__ `template<typename T> qword GetEntriesInCluster() const;`

__Parameters:__

- Template parameter:
- - T: a data type.

__Description:__

Returns the amount of T that can fit in a cluster.

---

### <a name="error"/>Error Codes:

- SFS_ERROR: Generic error
- SFS_ERROR_NONE: No error
- SFS_ERROR_INVALID_PATH: The path doesn't exist.
- SFS_ERROR_EXIST: Trying to write to a file that already exists.

### <a name="attributes"/>Attributs:

- SFS_ATTR_OVERWRITE: Enables overwriting of existing files.