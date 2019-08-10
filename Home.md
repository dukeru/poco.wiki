Build poco libraries using QNX SDP7.0 in MAC OS X

Some projects in poco libraries use -ldl option to include dl library but QNX SDP7.0 doesn't have separate dl library - It's included in C library.  Therefore, some Makefiles in the project should be modified like below. 
FYI, QNX is going to separate dl library from C library but it's not yet done as of July 2019. 


    | ifeq ($(POCO_CONFIG),FreeBSD)
    | SYSLIBS += -lssl -lcrypto -lz
    | else
    |+ifeq ($(POCO_CONFIG),QNX)
    |+SYSLIBS += -lssl -lcrypto -lz
    |+else
    | SYSLIBS += -lssl -lcrypto -lz -ldl
    | endif
    |+endif

I used following command to build whole projects except "PageCompiler,Data/ODBC,Data/MySQL"

      $ ./configure --config=QNX --omit=PageCompiler,Data/ODBC,Data/MySQL
      $ make CCVER=5.4.0,gcc_ntox86_64 POCO_TARGET_OSNAME=QNX

clean project

      $ make clean POCO_TARGET_OSNAME=QNX


