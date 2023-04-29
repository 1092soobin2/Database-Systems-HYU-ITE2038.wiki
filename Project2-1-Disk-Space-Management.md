# Layered Architecture
Database management system(DBMS) is organized in layers. Each layer works in isolation. The layer provides API with the upper layer. The upper layer should not be aware of the implementation of the below layer and not be modified even though there are some changes in the below layer.

# Disk Space Management Layer
The lowest layer of DBMS. This layer deals how the data is physically organized in disk. The disk space manager manages space on disk by mapping pages to locations on disk, loading pages from disk to memory, saving pages back to disk and ensuring writes. So there will be APIs such as read, write, alloc, dealloc, etc.

My implementation manages the disk space with file system by OS.

## Paginated File & Page Format
The database file consists of a set of 4KiB pages. The default(initial) file size is 10MiB.

There are three types of page.
- Header Page   
The first page of a database file (offset 0-4095) and contains metadata to manage a free page list and file space.   
    - [0-7]: First free page number. 0, If there is no free page. By this element, disk space manager manages free page list by LIFO.
    - [8-15]: Number of pages. It means size of the database file.
    - [16-4095]: Reserved
- Free Page   
Free pages are all linked.
    - [0-7]: Next free page number. 0, if end of the free page list.
- Allocated Page   
Disk space manager does not care about all the allocated pages.

## API

Six APIs are exported to its upper layer.

- page structure: `page_t`   
4KiB in-memory page structure to be provided to upper layer.

- Open database file: `int file_open_database_file (const char* pathname)`      
It opens an existing database file using `pathname` or create a new file if one not existed . If the file is newly created, set the metadata in header page and make free page list.

- Allocate page: `pagenum_t file_alloc_page (int fd)`    
Allocate an on-disk page from the free page list. If there are some free pages in free page list, get the first free page. Otherwise, **double the database file size** and get the first free page.
Before return, the page to be allocated is initialized.
- Free page: `void file_free_page (int fd, pagenum_t pagenum)`    
Free an on-disk page to the free page list. Add the page in free page list.
- Read page: `void file_read_page (int fd, pagenum_t pagenum, const page_t* dest)`    
Read an on-disk page into the in-memory page structure.
- Write page: `void file_write_page (int fd, pagenum_t pagenum, const page_t* src)`   
Write an in-memory page to the on-disk page. **Right after the write operation, `fsync()` is called for write to hit the disk.**
- Close database file: `void file_close_database_file()`   
Close all the database file opened before. There is a global variable storing `pathname` and `fd` of opened file.

## Google Test
In each test, following things (a, b, c ...) are tested.
1. File Initialization   
    a. The file is opened after `file_open_database_file()` called. `fd≥0`   
    b. The size of the newly created file, in other words, the number of page of the file.  It should be 2560.   
    c. The size of container for storing of file descriptor and pathname. It should be 0 after `file_close_database_file()` called.   
2. Page Management   
Allocate two pages by calling `file_alloc_page()` twice, and free latter one by calling `file_free_page()`.   
    a. The page number of first allocated page. By my algorithm, it should be 1.   
    b. The page number of second allocated page. It should be 2.   
    c. The free page list. It should be {2, 3, ..., 2559, 0}   
3. Page I/O   
Allocate one page by calling `file_alloc_page()`. Read the page from disk by calling `file_read_page()`, modify the page and save the page to disk by calling `file_write_page()`.   
    a. Data inside a newly allocated page. There should be no data. Because the page is initialized in `file_alloc_page()` before allocation.   
    b. Data inside the page after modification. The page should be updated as what I set.   