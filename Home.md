# How to use the Makfile
## Modify Makefile for new project
1. Modify Version number
`VERSION = 1`
`SUBLEVEL = 0`
`PATCHLEVEL = 12`
`EXTRAVERSION = -rc1`
1. TARGET ：= target
1. In top directory Makefile obj-y += subdir/
## Quote Version.h
`const char version_string[] = TEST_VERSION " " TEST_COMPILE_BY "@" TEST_COMPILE_HOST" (" TEST_DATE " - " TEST_TIME ")";`
