## Introduction

We have recently added the option to add personal files to the directory. This option is still in beta mode, which means it does not work smoothly.

## Adding Books - General

Orayta can process text files, web pages (HTML), and PDF files.

Text files must be in utf-8.

Currently search is only possible in text files, but this will change.

## Adding books automatically

You can add books through the software by clicking File > import. This open a panel that lets you choose to add individual files or add entire folders.
## Add books manually

On Linux the books are saved in two places:

/usr/share/Orayta/Books - for system files.

~/.Orayta - for user's files. (Files added by [adding files automatically](#adding-books-automatically) will be copied here).

On Windows, you can manually add files to the Books folder that is inside the folder you originally installed.

You can add files and folders to any of the above locations, and they will appear in the Orayta the next time you start the program.

## Sources for adding books

There are many sites around the Internet that hold many ספרי קודש but do not allow them to be used only for personal use, and do not allow these books to be added to Orayta's regular database. Although in most cases there is no problem downloading pages and files from these sites and add them independently to the database of Orayta.

## Setup files

For proper operation, you need to create a file for each of the files you add. A configuration file is a file whose name is the same as the name of the book, except the .conf extension. A configuration file must contain the following values:

DisplayName = "Book Name"
UniqueId = "Unique number"

The name of the book is the name you want the software to display for your book. A unique number is an identifying number that must be unique to each of the books in Orayta, regardless of their origin. Currently the existing books in the system use numbers between 1 and 3000, so you can give any number greater than 3000.

## Headers for text files

If you add a plain text file to Orayta, it will appear in the program as a large block that can only be manually browsed. Now we will explain how to create references to chapters and the like in the same way as in the system books:

It recognizes titles by special symbols that appear at the beginning of the line. The signs are:

$ - title for each book.

\# - Level 5 header.

^ - Level 4 header.

@ - Level 3 header.

~ - Level 2 header.

! Level 1 header.

### Examples

The following line:

```
@ Chapter III
```
Tells Orayta to produce a level 3 title called "Chapter 3", and to generate a reference to this heading at the top of the page. In the same way the line
```
~ Halacha 19
```

Will produce a level 2 header and reference is appropriate.