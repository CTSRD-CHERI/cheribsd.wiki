| Failing Test | MIPS status | CheriABI status |
|--------------|-------------|-----------------|
| libnv.cnv_tests.cnvlist_free_nvlist_array | ? | Failing |
| libnv.cnv_tests.cnvlist_free_string_array | ? | Failing |
| libnv.cnv_tests.cnvlist_get_bool_array | ? | Failing |
| libnv.cnv_tests.cnvlist_get_descriptor_array | ? | Failing |
| libnv.cnv_tests.cnvlist_get_number_array | ? | Failing |
| libnv.cnv_tests.cnvlist_get_nvlist_array | ? | Failing |
| libnv.cnv_tests.cnvlist_get_string_array | ? | Failing |
| libnv.cnv_tests.cnvlist_take_bool_array | ? | Failing |
| libnv.cnv_tests.cnvlist_take_number_array | ? | Failing |
| libnv.cnv_tests.cnvlist_take_nvlist_array | ? | Failing |
| libnv.cnv_tests.cnvlist_take_string_array | ? | Failing |
| libnv.nv_array_tests.nvlist_bool_array__basic | ? | Failing |
| libnv.nv_array_tests.nvlist_bool_array__pack | ? | Failing |
| libnv.nv_array_tests.nvlist_clone_array | ? | Failing |
| libnv.nv_array_tests.nvlist_descriptor_array__basic | ? | Failing |
| libnv.nv_array_tests.nvlist_descriptor_array__pack | ? | Failing |
| libnv.nv_array_tests.nvlist_number_array__basic | ? | Failing |
| libnv.nv_array_tests.nvlist_number_array__pack | ? | Failing |
| libnv.nv_array_tests.nvlist_nvlist_array__basic | ? | Failing |
| libnv.nv_array_tests.nvlist_nvlist_array__pack | ? | Failing |
| libnv.nv_array_tests.nvlist_nvlist_array__travel | ? | Failing |
| libnv.nv_array_tests.nvlist_nvlist_array__travel_alternative | ? | Failing |
| libnv.nv_array_tests.nvlist_string_array__basic | ? | Failing |
| libnv.nv_array_tests.nvlist_string_array__pack | ? | Failing |
| libc.c063.fchownat_test.fchownat_fd | ? | Failing |
| libc.c063.fchownat_test.fchownat_fderr3 | ? | Failing |
| libc.c063.fchownat_test.fchownat_fdlink | ? | Failing |
| libc.gen.ftok_test.ftok_link | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.locale.mbrtoc16_test.mbrtoc16_c_locale_test | ? | Failing |
| libc.locale.mbrtoc16_test.mbrtoc16_iso_8859_15_test | ? | Failing |
| libc.locale.mbrtoc16_test.mbrtoc16_iso_8859_1_test | ? | Failing |
| libc.locale.mbrtoc16_test.mbrtoc16_utf_8_test | ? | Failing |
| libc.locale.mbtowc_test.mbtowc | ? | [Fixed in 92bb865](https://github.com/CTSRD-CHERI/cheribsd/commit/92bb865) |
| libc.regex.exhaust_test.regcomp_too_big | Failing | Failing |
| libc.regex.regex_att_test.repetition | ? | Failing |
| libc.regex.regex_test.complex | ? | Failing |
| libc.setjmp.setjmp_test.setjmp | ? | Failing |
| libc.setjmp.setjmp_test.sigsetjmp_save | ? | Failing |
| libc.setjmp.threadjmp_test.setjmp | ? | Failing |
| libc.setjmp.threadjmp_test.sigsetjmp_save | ? | Failing |
| libc.stdio.fopen_test.fdopen_close | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.stdio.fopen_test.fdopen_err | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.stdio.fopen_test.fdopen_seek | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.stdio.printfloat_test.decimal_rounding | Failing | Failing |
| libc.stdio.scanfloat_test.rounding_tests | Failing | Failing |
| libc.stdio.scanfloat_test.strtod | Failing | Failing |
| lib.libc.stdlib.cxa_thread_atexit_test.cxx__thread_inf_dtors | Failing | Passing? |
| lib.libc.stdlib.cxa_thread_atexit_test.cxx__thread_local_add_while_calling_dtors | Failing | Passing? |
| lib.libc.stdlib.cxa_thread_atexit_test.cxx__thread_local_after | Failing | Passing? |
| lib.libc.stdlib.cxa_thread_atexit_test.cxx__thread_local_before | Failing | Passing? |
| libc.stdlib.posix_memalign_test.posix_memalign_basic | ? | Failing |
| libc.string.wcscoll_test.strcoll_vs_strxfrm | Failing | Failing |
| libc.string.wcsnlen_test.foo | ? | [Fixed in 5f44eb0](https://github.com/CTSRD-CHERI/cheribsd/commit/5f44eb0) |
| libc.string.wcsnlen_test.glorp | ? | [Fixed in 5f44eb0](https://github.com/CTSRD-CHERI/cheribsd/commit/5f44eb0) |
| libc.string.wcsnlen_test.nul | ? | [Fixed in 5f44eb0](https://github.com/CTSRD-CHERI/cheribsd/commit/5f44eb0) |
| libc.sys.access_test.access_access | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.getcontext_test.setcontext_link | ? | Failing |
| lib.libc.sys.mincore_test.mincore_resid | Failing | Passing? |
| libc.sys.mprotect_test.mprotect_access | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.msgget_test.msgget_limit | ? | [Fixed in 64c25d8](https://github.com/CTSRD-CHERI/cheribsd/commit/64c25d8) |
| libc.sys.msgget_test.msgget_mode | ? | Failing |
| libc.sys.stat_test.stat_chflags | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.stat_test.stat_mtime | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.stat_test.stat_perm | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.stat_test.stat_size | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.stat_test.stat_symlink | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.write_test.write_err | ? | [Partially fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.write_test.write_pos | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libc.sys.write_test.write_ret | ? | [Fixed in 8665919](https://github.com/CTSRD-CHERI/cheribsd/commit/8665919) |
| libcrypt.crypt_test.crypt_salts | ? | Failing |
| libthr.cond_test.cond_timedwait_race | ? | Failing |
| libthr.condwait_test.cond_wait_mono | ? | Failing |
| libthr.condwait_test.cond_wait_real | ? | Failing |
| libthr.mutex_test.mutex2 | ? | Failing |
| libthr.mutex_test.mutex3 | Failing | Failing |
| libthr.sem_test.before_start_no_threads | ? | Failing |
| libthr.timedmutex_test.mutex2 | Failing | Failing |
| libthr.timedmutex_test.mutex3 | Failing | Failing |
| lib.libproc.proc_test.symbol_sort_local | Failing | Passing? |
| lib.libproc.proc_test.symbol_lookup | Failing | Passing? |
| lib.msun.trig_test.special | Failing | Passing? |