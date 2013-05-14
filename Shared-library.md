The files d.h and d.c can help with building sample shared library

Linux users need to build an additional target k_dyn and use ./k_dyn for loading shared libs.
OSX users can use ./k

sample command to build the shared lib
>gcc -fPIC -shared d.c -o shared.so

invoke the k shell
Linux - rlwrap ./k_dyn
OSX   - rlwrap ./k

 b:\`"<full path>/shared.so" 2: (`myadd,2);

 b[2;3]

5

Note: the backtick "\`" doesn't show up in wiki page, but they are absolutely essential before the single quote in shared lib path and also before the function name.
If you are having trouble with loading, try specifying full path of shared library.
