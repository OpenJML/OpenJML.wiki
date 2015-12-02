## 2009.03.22

  * [[Chalin](PatriceChalin)] Ran tests of version [1234](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1234) (plus changes to be commited to 1235) built using Java 6 as default ... under Cygwin (~30 min); results: results: **0** errors and **44** failures (19238 tests). Log file: sl12:RunJDTCoreTests 20090322-170016.xml. Used Eclipse **3.4**.0. Core test projects at v_874; all other projects at HEAD (relative to an Oct. 16 sync). All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); test_0002_JML2Sanity (known issue under Windows); and a new JML5 test expected to fail. While I did not use vm args in the launch configuration, I did launch Eclipse itself with "-vmargs -Xmx512M". 

## 2009.02.19

  * [[Chalin](PatriceChalin)] Ran tests of version [1209](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1209) built using Java 6 as default ... under Cygwin (~30 min); results: results: **0** errors and **44** failures (19238 tests). Log file: sl12:.... Used Eclipse **3.4**.0. Core test projects at v_874; all other projects at HEAD (relative to an Oct. 16 sync). All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). While I did not use vm args in the launch configuration, I did launch Eclipse itself with "-vmargs -Xmx512M". 

## 2009.01.28

  * [[Chalin](PatriceChalin)] Ran tests of version [1193](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1193) ([commit notes](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs/jml4/trunk/org.eclipse.jdt.core/notes/commit/2009-01-10.html)) built using Java 6 as default ... under Cygwin (~30 min); results: results: **0** errors and **44** failures (19238 tests). Log file: sl12:~chalin/dev/logs/RunJDTCoreTests 20090128-125221.xml. Used Eclipse **3.4**.0. Core test projects at v_874; all other projects at HEAD (relative to an Oct. 16 sync). All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). While I did not use vm args in the launch configuration, I did launch Eclipse itself with "-vmargs -Xmx512M". 

## 2009.01.10

  * [[Chalin](PatriceChalin)] Ran tests of version [1186](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1186) ([commit notes](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs/jml4/trunk/org.eclipse.jdt.core/notes/commit/2009-01-10.html)) built using Java 6 as default ... under Cygwin (~30 min); results: results: **0** errors and **44** failures (19238 tests). Log file: sl12:~chalin/dev/logs/RunJDTCoreTests 20090110-203525.xml. Used Eclipse **3.4**.0. Core test projects at v_874; all other projects at HEAD (relative to an Oct. 16 sync). All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). While I did not use vm args in the launch configuration, I did launch Eclipse itself with "-vmargs -Xmx512M". 

## 2008.12.13

  * [[Chalin](PatriceChalin)] Ran tests of version [1166](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1166) ([commit notes](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs/jml4/trunk/org.eclipse.jdt.core/notes/commit/2008-12-12.html?revision=1166&pathrev=1166)) built using Java 6 as default ... under Cygwin (~29 min); results: results: **0** errors and **50** failures (19238 tests). Log file: sl12:~chalin/dev/logs/RunJDTCoreTests 20081213-001457.xml. Used Eclipse **3.4**. Core test projects at v_874; all other projects at HEAD (relative to an Oct. 16 sync). All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows) and 6 ESC tests. 

> To clarify: while I did not use vm args in the launch configuration, I did launch Eclipse itself with "-vmargs -Xmx512M". 

## 2008.11.26

  * [[Chalin](PatriceChalin)] Ran tests of version [1146](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1146) built using Java 6 as default ... under Cygwin (~43 min); results: results: **0** errors and **48** failures (19238 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20081126-220714.xml for details. Used Eclipse **3.4**. Core test projects at v_874; all other projects at HEAD (relative to an Oct. 16 sync). All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). Did not need mx vm arg in launch config. 

## 2008.10.16

  * [[Chalin](PatriceChalin)] Ran tests of version [1146](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1146) ... under Cygwin (~59 min); results: results: **0** errors and **54** failures (26817 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20081016-103037.xml for details. Used Eclipse **3.4**. Core test projects at v_874; all other projects at HEAD. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). 

> **NOTE**: VM arg -Xmx512 added to the launch configuration. 

## 2008.10.15

  * [[Chalin](PatriceChalin)] Ran tests of version [1146](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1146) ... under Cygwin (~59 min); results: results: **0** errors and **54** failures (26817 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20081015-230136.xml for details. Used Eclipse **3.4**. Had to add VM arg -Xmx512 to the launch configuration of the tests otherwise I was getting 'Exception in thread "Java indexing" java.lang.OutOfMemoryError: Java heap space'. Core test projects at v_874; all other projects at the version with date at or before 20080613. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). 

## 2008.07.21

  * [levedagiannas] Ran tests of version [1082](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1082) ... under Fedora (~30 min); results: **0** errors and **48** failures (18872 tests). See ps3:~leved_gi/dev/logs/RunJDTCoreTests 20080721-154902.xml for details. Used Eclipse **3.4RC4**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass. 

## 2008.06.25

  * [[Chalin](PatriceChalin)] Ran tests of version [1025](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1025) ... under Cygwin (~59 min); results: **0** errors and **54** failures (26792 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080625-222022.xml for details. Used Eclipse **3.4RC4**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). 

## 2008.06.23

  * [levedagiannas] Ran tests of version [1020](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1020) ... under Fedora (~40 min); results: **0** errors and **54** failures (26261 tests). See ps3:~leved_gi/dev/logs/RunJDTCoreTests 20080623-114222.xml for details. Used Eclipse **3.4RC4**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass. 

## 2008.06.19

  * [[Chalin](PatriceChalin)] Ran tests of version [1010](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1010) ... under Cygwin (~59 min); results: **0** errors and **54** failures (26792 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080619-230602.xml for details. Used Eclipse **3.4RC4**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). 
  * [levedagiannas] Ran tests of version [1010](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=1010) ... under Fedora (~40 min); results: **0** errors and **54** failures (26261 tests). See ps3:~leved_gi/dev/logs/RunJDTCoreTests 20080619-131805.xml for details. Used Eclipse **3.4RC4**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass. 

## 2008.06.16

  * [perryjames] Ran tests of version [991](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=991) ... under Ubuntu (~36 min); results: **0** errors and **54** failures (26261 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080616-130259.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass. 

## 2008.06.12

  * [levedagiannas] Ran tests of version [975](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=975) ... under Fedora (~60 min); results: **0** errors and **54** failures (26261 tests). See ps3:~leved_gi/dev/logs/RunJDTCoreTests 20080612-102159.xml for details. Used Eclipse **3.4M6**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass. 

## 2008.06.10

  * [perryjames] Ran tests of version [964](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=964) ... under Ubuntu (~36 min); results: **0** errors and **54** failures (26261 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080610-201553.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass. 

## 2008.06.07

  * Jlee?] Ran tests of version [957](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=957) ... under Mac OS X ; results: **0** errors and **48** failures (19226 tests). Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests except for esc tests pass (currently, I am not working on an esc part); 

## 2008.06.06

  * [[Chalin](PatriceChalin)] Ran tests of version [956](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=956) ... under Cygwin (~56 min); results: **2** errors and **54** failures (26792 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080606-232613.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_872. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). 
  * Similar results to the ones reported above have been obtained under Linux. 
  * [[Chalin](PatriceChalin)] Ran tests of version [950](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=950) ... under Cygwin (~57 min); results: **0** errors and **54** failures (26786 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080606-192459.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_869. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0002_JML2Sanity (known issue under Windows). 
  * [g_karab] Ran tests of version [941](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=939) ... under (Slackware 11.1) Linux (~31 min); results: **0** errors and **54** failures (26221 tests). See sl12: ~g_karab/dev/logs/RunJDTCoreTests 20080606-152018.xml for detail. Used Eclipse **3.4RC3**; all projects at HEAD, except core tests projects at v_867. All JML4 specific tests pass. 
  * [g_karab] Ran tests of version [939](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=939) ... under (Slackware 11.1) Linux (~32 min); results: **0** errors and **54** failures (26201 tests). See sl12: ~g_karab/dev/logs/RunJDTCoreTests 20080606-142519.xml for detail. Used Eclipse **3.4RC3**; all projects at HEAD, except core tests projects at v_866. All JML4 specific tests pass. 
  * [perryjames] Ran tests of version [935](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=935) ... under Ubuntu (~36 min); results: **0** errors and **53** failures (26184 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080606-130735.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_864. All JML4 specific tests pass. 
  * [perryjames] Ran tests of version [924](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=924) ... under Ubuntu (~36 min); results: **0** errors and **70** failures (26001 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080606-115740.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_858. All JML4 specific tests pass. 
  * [g_karab] Ran tests of version [923](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=923) ... under (Slackware 11.1) Linux (~39 min); results: **0** errors and **53** failures (26050 tests). See sl12: ~g_karab/dev/logs/RunJDTCoreTests 20080606-124333.xml for detail. Used Eclipse **3.4RC3**; all projects at HEAD, except core tests projects at v_859. All JML4 specific tests pass. 

## 2008.06.05

  * [[Chalin](PatriceChalin)] Ran tests of version [907](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=907) ... under Cygwin (~66 min); results: **0** errors and **54** failures (26476 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080605-233801.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_855. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_1500_spec* (known issue) and 5 FSPV tests + two others (because of Win \r's). 
  * [[Chalin](PatriceChalin)] Ran tests of version [846](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=846) ... under Cygwin (~66 min); results: **0** errors and **54** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080605-145040.xml for details. Used Eclipse **3.4RC3**; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_1500_spec* (known issue) and 5 FSPV tests (because of Win \r's). 

> I suspect that the high number of failures is due to the use of RC3. Will investigate further. 

## 2008.06.03

  * [jlee] Ran tests of version [854](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=854) ... under Mac; results: **0** errors and **25** failures (18530 tests). Used Eclipse **3.4 m7**; all projects at HEAD, except core test projects at v_853. All JML4-specific tests pass. 

## 2008.06.02

  * [[Chalin](PatriceChalin)] Ran tests of version [846](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=846) ... under Cygwin (~80 min); results: **0** errors and **31** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080602-194754.xml for details. Used Eclipse **3.4M7**; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0001_simple, test_0002_and_and. 
  * [perryjames] Ran tests of version [845](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=845) ... under Linux (~31 min); results: **0** errors and **31** failures (25148 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080602-152621.xml for details. Used Eclipse **3.4 m7**; all projects at HEAD, except core test projects at v_853. All JML4-specific tests pass. 

## 2008.05.30

  * [perryjames] Ran tests of version [824](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=824) ... under Ubuntu (~25 min); results: **0** errors and **40** failures (25148 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080530-173118.xml for details. Used Eclipse **3.4 I20080409-1425**; all projects at HEAD, except core test projects at v_853. All JML4-specific tests pass. 

## 2008.05.28

  * [perryjames] Ran tests of version [811](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=811) ... under Ubuntu (~25 min); results: **0** errors and **40** failures (25148 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080528-195112.xml for details. Used Eclipse **3.4 I20080409-1425**; all projects at HEAD, except core test projects at v_853. All JML4-specific tests pass. 

## 2008.05.25

  * [perryjames] Ran tests of version [794](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=794) ... under Ubuntu (~25 min); results: **0** errors and **40** failures (25148 tests). See ps4:~p_jame/dev/logs/RunJDTCoreTests 20080525-180333.xml for details. Used Eclipse **3.4 I20080409-1425**; all projects at HEAD, except core test projects at v_853. All JML4-specific tests pass. 

## 2008.05.22

  * [[Chalin](PatriceChalin)] Ran tests of version [782](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=782) ... under Cygwin (~75 min); results: **0** errors and **31** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080522-223515.xml for details. Used Eclipse **3.4M7**; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); and test_0001_simple, test_0002_and_and. (Note that I now have Isabelle installed and running under Cygwin. Hence the tests previously failing for lack of Isabelle are now passing.) 

## 2008.05.18

  * [[Chalin](PatriceChalin)] Ran tests of version [762](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=762) ... under Cygwin (~80 min); results: **0** errors and **31** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080518-234452.xml for details. Used Eclipse **3.4M7**; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec); test_100[1345]* (since they contain annotated while loops unprovable by Simplify and CVC3) and test_000[12]* since they contain quantifiers that Simplify and CVC3 are unable to prove); and test_035[56]_methodCallsIn*: fail because merging in of specs is temporarily unavailable. 

## 2008.05.15

  * [[Chalin](PatriceChalin)] Ran tests of version [750](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=750) ... under Cygwin (~90 min); results: **0** errors and **36** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080515-034904.xml for details. Used Eclipse **3.4M7**; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec) and test_100[1345]* (since they contain annotated while loops unprovable by Simplify and CVC3) and test_000[12]* since they contain quantifiers that Simplify and CVC3 are unable to prove). 

## 2008.05.12

  * [[Chalin](PatriceChalin)] Ran tests of version [731](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=731) ... under Cygwin (~85 min); results: **0** errors and **33** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080512-063103.xml for details. Used Eclipse **3.4M7**; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec) and test_100[1345]* (since they contain annotated while loops unprovable by Simplify and CVC3). 

## 2008.05.06

  * [[Chalin](PatriceChalin)] Ran tests of version [718](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=718) ... under Cygwin (~85 min); results: **0** errors and **33** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080506-221911.xml for details. Used Eclipse **3.4M7**; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec) and test_100[1345]* (since they contain annotated while loops unprovable by Simplify and CVC3). 

## 2008.05.04

  * [[Chalin](PatriceChalin)] Ran tests of version [714](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=714) ... under Cygwin (~85 min); results: **0** errors and **32** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080504-120703.xml for details. Used Eclipse 3.4M6a; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec) and test_9002_countDownWithSideEffect. 

## 2008.04.26

  * Jooyong?] Ran tests of version [695](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=695) ... under Mac OS X 10.5.2 with 2.2 GHz Intel Cord 2 Duo (~20 min); results: **0** errors and **20** failures (18530 tests). See RunJDTCoreTests 20080426-015447.xml (downloadable from patch request 1948406) for details. Used Eclipse 3.4M6a; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except ESC-related tests. 

## 2008.04.25

  * [[Chalin](PatriceChalin)] Ran tests of version [695](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=695) ... under Cygwin (~84 min); results: **0** errors and **30** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080425-212109.xml for details. Used Eclipse 3.4M6a; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec) and test_9002_countDownWithSideEffect. 

## 2008.04.22

  * [[Chalin](PatriceChalin)] Ran tests of version [687](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=687) ... under Cygwin (~84 min); results: **0** errors and **31** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080422-200415.xml for details. Used Eclipse 3.4M6a; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except: test_002_CVC3 (since I do not have the cvc3 exec) and test_9002_countDownWithSideEffect. 

## 2008.04.20

  * [[Chalin](PatriceChalin)] Ran tests of version [677](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=677) ... under Cygwin (~75 min); results: **0** errors and **30** failures (26013 tests). See hs2:~chalin/dev/logs/RunJDTCoreTests 20080420-234619.xml for details. Used Eclipse 3.4M6a; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.04.17

  * [[Chalin](PatriceChalin)] Ran tests of version [668](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=668) ... under Cygwin (~75 min); results: **0** errors and **30** failures (26013 tests). See hs2:~chalin/dev/logs/RunJDTCoreTests 20080417-233148.xml for details. Used Eclipse 3.4M6a; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.04.15

  * [[Chalin](PatriceChalin)] Ran tests of version [650](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=650) ... under Cygwin (~75 min); results: **0** errors and **30** failures (26013 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080415-162251.xml for details. Used Eclipse 3.4M6; all projects at HEAD, except core test projects at v_853. All JML4 specific tests pass except those using cvc3 (since I do not have the exec) and the while loop tests 192, 1001 and 1003. 

## 2008.04.14

  * [[Chalin](PatriceChalin)] Ran tests of version [638](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=638) ... under Cygwin (~75 min); results: **0** errors and **30** failures (25679 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080414-124904.xml for details. Used Eclipse 3.4M6; all projects at HEAD, except core test projects at **v_852**. All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.04.13

  * [[Chalin](PatriceChalin)] Ran tests of version [634](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=634) ... under Cygwin (~82 min); results: **0** errors and **30** failures (25679 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080413-081539.xml for details. Used Eclipse 3.4M6; all projects at HEAD, except core test projects at **v_852**. All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.04.12

  * [[Chalin](PatriceChalin)] Ran tests using the same setup as the next bullet and got the same results (hs2:~chalin/dev/logs/RunJDTCoreTests 20080412-235437.xml), except that I was using Eclipse 3.4M6a. 
  * [[Chalin](PatriceChalin)] Ran tests of version [634](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=634) ... under Cygwin (~81 min); results: **1** errors and **47** failures (25707 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080412-204625.xml for details. Used Eclipse 3.4M6; all projects at HEAD. All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 
  * [[Chalin](PatriceChalin)] Ran tests of version [621](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=621) ... under Cygwin (~77 min); results: **0** errors and **27** failures (25474 tests). See sl12:~chalin/dev/logs/RunJDTCoreTests 20080412-125740.xml for details. Used Eclipse 3.4M6; all projects at HEAD except for org.eclipse.core.tests.resources (v20080224); all eclipse test projects at v_843 (which matches JML4's version). All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.04.11

  * [[Chalin](PatriceChalin)] Ran tests of version [617](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=617) ... under Cygwin (~83 min); results: **0** errors and **27** failures (25454 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080411-232622.xml for details. Used Eclipse 3.4M6; all projects at HEAD except for org.eclipse.core.tests.resources (v20080224); all eclipse test projects at v_841 (which matches JML4's version). All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.04.10

  * [[Chalin](PatriceChalin)] Ran tests of version [598](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=598) ... under Cygwin (~83 min); results: **0** errors and **27** failures (25365 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080410-215652.xml for details. Used Eclipse 3.4M6; all projects at HEAD except for org.eclipse.core.tests.resources (v20080201); all eclipse test projects at v_839 (which matches JML4's version). All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 
  * [[Chalin](PatriceChalin)] Ran tests of version [596](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=596) ... under Cygwin (~75 min); results: **0** errors and **27** failures (25365 tests). See sl12:~/chalin/dev/logs/RunJDTCoreTests 20080410-213502.xml for details. Used Eclipse 3.4M6; all projects at HEAD except for org.eclipse.core.tests.resources (v20080201); all eclipse test projects at v_839 (which matches JML4's version). All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.04.09

  * [perryjames] Ran tests of version 590 ... under Ubuntu; results: 0 errors and 27 failures (24634 tests). See ps4:~/p_jame/dev/logs/v560_RunJDTCoreTests 20080409-195227.xml for details. Used Eclipse 3.4 N20080219-1124; All 305 JML4 specific tests pass. 

## 2008.04.08

  * [[Chalin](PatriceChalin)] Ran tests of version [584](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=584) ... under Cygwin (~83 min); results: **0** errors and **27** failures (25165 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080408-213156.xml for details. Used Eclipse 3.4M6; all projects at HEAD except for org.eclipse.core.tests.resources (v20080201); all eclipse test projects at v_837 (which matches JML4's version). All JML4 specific tests pass except those using cvc3 (since I do not have the exec). 

## 2008.03.28

  * [[Chalin](PatriceChalin)] Ran tests of version [573](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=573) ... under Cygwin (~75 min); results: **0** errors and **27** failures (25165 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080328-174310.xml for details. Used Eclipse 3.4 N20080218-0010; all projects at HEAD except for org.eclipse.core.tests.resources (v20080201); all eclipse test projects at v_837 (which matches JML4's version). All non-ESC JML4 specific tests pass. 

## 2008.03.16

_finally able to upload results_.   
Note that 

  * corrupted parser tables were introduced with 544, and regenerating them is necessary for several versions afterwards. 
  * new errors were introduced in 545 
  * [perryjames] Ran tests of version [560](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=560) \+ generate parser ... under Ubuntu (in ~34 min); results: 0 errors and 27 failures. See ps4:~/p_jame/dev/logs/v560_RunJDTCoreTests 20080311-182158.xml for details. 
  * [perryjames] Ran tests of version [559](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=559) \+ generate parser ... under Ubuntu (in ~34 min); results: 0 errors and 27 failures. See ps4:~/p_jame/dev/logs/v559_RunJDTCoreTests 20080311-091247.xml for details. 
  * [perryjames] Ran tests of version [553](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=553) \+ generate parser ... under Ubuntu (in ~34 min); results: 0 errors and 27 failures. See ps4:~/p_jame/dev/logs/v553_RunJDTCoreTests 20080311-102049.xml for details. 
  * [perryjames] Ran tests of version [547](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=547) \+ generate parser ... under Ubuntu (in ~34 min); results: 0 errors and 30 failures. See ps4:~/p_jame/dev/logs/v547_RunJDTCoreTests 20080311-121058.xml for details. 
  * [perryjames] Ran tests of version [545](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=545) \+ generate parser ... under Ubuntu (in ~34 min); results: 0 errors and 30 failures. See ps4:~/p_jame/dev/logs/v545_RunJDTCoreTests 20080316-120342.xml for details. 
  * [perryjames] Ran tests of version [544](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=544) \+ generate parser ... under Ubuntu (in ~34 min); results: 0 errors and 22 failures. See ps4:~/p_jame/dev/logs/v544_RunJDTCoreTests 20080316-100447.xml for details. 
  * [perryjames] Ran tests of version [544](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=544) ... was unable to comlete the tests 
  * [perryjames] Ran tests of version [543](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=543) ... under Ubuntu (in ~35 min); results: 0 errors and 22 failures. See ps4:~/p_jame/dev/logs/v543_RunJDTCoreTests 20080312-124500.xml for details. 
  * [perryjames] Ran tests of version [542](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=542) ... under Ubuntu (in ~35 min); results: 0 errors and 22 failures. See ps4:~/p_jame/dev/logs/v542_RunJDTCoreTests 20080312-113429.xml for details. 
  * [perryjames] Ran tests of version [541](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=541) ... under Ubuntu (in ~35 min); results: 0 errors and 22 failures. See ps4:~/p_jame/dev/logs/v541_RunJDTCoreTests 20080312-103232.xml for details. 
  * [perryjames] Ran tests of version [540](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=540) ... under Ubuntu (in ~35 min); results: 0 errors and 22 failures. See ps4:~/p_jame/dev/logs/v540_RunJDTCoreTests 20080312-091012.xml for details. 
  * [perryjames] Ran tests of version [539](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=539) ... under Ubuntu (in ~35 min); results: 0 errors and 22 failures. See ps4:~/p_jame/dev/logs/v539_RunJDTCoreTests 20080312-082758.xml for details. 
  * [perryjames] Ran tests of version [531](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=531) ... under Ubuntu (in ~35 min); results: 0 errors and 22 failures. See ps4:~/p_jame/dev/logs/v531_RunJDTCoreTests 20080311-130133.xml for details. 

## 2008.02.20

  * [[Chalin](PatriceChalin)] Ran tests of version [531](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=531) ... under Cygwin; results: **1** errors and **22** failures (25169 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080219-221545.xml for details. Used Eclipse 3.4 N20080218-0010; all projects at HEAD. All 222 JML4 specific tests pass. 

## 2008.02.19

  * All eclipse.org 3.4 releases (up to and including v_837) have been merged into the jml4 trunk. Note that as of now, we can revert to using the HEAD release of the Eclipse test projects. 
  * [[Chalin](PatriceChalin)] Ran tests of version [529](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=529) ... under Cygwin; results: **1** errors and **22** failures (25169 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080219-094123.xml for details. Used Eclipse 3.4M3; test projects at HEAD; debug core at v20080128 (everything else is at HEAD). 
    * All 222 JML4 specific tests pass. 

## 2008.02.18 Eclipse 3.4

As of today we are reverting to development for Eclipse 3.4. Before we can start development proper, we need to merge in all releases that have been made for the Eclipse 3.4 JDT Core, namely v_800 to v_837. 

  * [perryjames] Ran tests of version [492](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=492) ... under Ubuntu (in ~32 min); results: 0 errors and **20** failures. See ps4:~/p_jame/dev/logs/v825-3.4m3-RunJDTCoreTests 20080218-223330.xml for details. 
  * [perryjames] Ran tests of version [490](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=490) ... under Ubuntu (in ~32 min); results: 0 errors and **17** failures. See ps4:~/p_jame/dev/logs/v824-3.4m3-RunJDTCoreTests 20080218-210434.xml for details. 
  * [perryjames] Ran tests of version [474](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=474) ... under Ubuntu (in ~32 min); results: 0 errors and **17** failures. See ps4:~/p_jame/dev/logs/v819-3.4m3-RunJDTCoreTests 20080218-200918.xml for details. 
  * [[Chalin](PatriceChalin)] Ran tests of version [471](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=471) ... under Cygwin (in ~75 min); results: 0 errors and **17** failures (24293 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080218-181714.xml for details. Used Eclipse 3.4M3; test projects at v_818 (matching the jml4 jdt core); debug core at v20080128 (everything else is at HEAD). The two extra failures are for testBug86769, but it seems ok (e.g. interchange of "class" vs. "interface" in the expected output). 
  * [perryjames] Ran tests of version [466](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=466) ... under Ubuntu (in ~32 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v816-3.4m3-RunJDTCoreTests 20080218-181927.xml for details. 
  * [perryjames] Ran tests of version [458](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=458) ... under Ubuntu (in ~38 min); results: 0 errors and **18** failures. See ps4:~/p_jame/dev/logs/v814-3.4m3-RunJDTCoreTests 20080218-174122.xml for details. 
  * [perryjames] Ran tests of version [450](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=450) ... under Ubuntu (in ~32 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v811-3.4m3-RunJDTCoreTests 20080218-165520.xml for details. 
  * [perryjames] Ran tests of version [447](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=447) ... under Ubuntu (in ~32 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v810-3.4m3-RunJDTCoreTests 20080218-144252.xml for details. 
  * [[Chalin](PatriceChalin)] Ran tests of version [446](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=446) ... under Cygwin (in ~75 min); results: 0 errors and **15** failures (24004 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080218-142308.xml for details. Used Eclipse 3.4M3; test projects at v_810 (matching the jml4 jdt core); debug core at v20080128 (everything else is at HEAD). 
  * [perryjames] Ran tests of version [441](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=441) ... under Ubuntu (in ~32 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v808-3.4m3-RunJDTCoreTests 20080218-140204.xml for details. 
  * [perryjames] Ran tests of version [435](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=435) ... under Ubuntu (in ~32 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v806-3.4m3-RunJDTCoreTests 20080218-131708.xml for details. 
  * [[Chalin](PatriceChalin)] Ran tests of version [434](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=434) ... under Cygwin (in ~75 min); results: 0 errors and **15** failures (23827 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080218-125426.xml for details. Used Eclipse 3.4M3; test projects at v_806 (matching the jml4 jdt core); debug core at v20080128 (everything else is at HEAD). 
  * [perryjames] Ran tests of version [428](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=428) ... under Ubuntu (in ~32 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v803-3.4m3-RunJDTCoreTests 20080218-115756.xml for details. 
  * [perryjames] Ran tests of version [425](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=425) ... under Ubuntu (in ~31 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v802-3.4m3-RunJDTCoreTests 20080218-103705.xml for details. 
  * [[Chalin](PatriceChalin)] Ran tests of version [424](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=424) ... under Cygwin (in ~75 min); results: 0 errors and **15** failures (23827 tests). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080218-100951.xml for details. Used Eclipse 3.4M3; test projects at v_802 (matching the jml4 jdt core); debug core at v20080128 (everything else is at HEAD). 
  * [[Chalin](PatriceChalin)] Ran tests of version [420](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=420) ... under Cygwin (in ~75 min); results: 0 errors and **15** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080218-075127.xml for details. Used Eclipse 3.4M3; test projects at v_801 (matching the jml4 jdt core); debug core at v20080128 (everything else is at HEAD). Specifically the tests that fail are: 
        
        2 <testcase name="test0003" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
        1 <testcase name="test0012" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
        1 <testcase name="test0020" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
        2 <testcase name="test0034" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
        2 <testcase name="test0041" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
        1 <testcase name="test0053" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
        1 <testcase name="test013" classname="org.eclipse.jdt.core.tests.compiler.regression.BatchCompilerTest">
        3 <testcase name="test031" classname="org.eclipse.jdt.core.tests.compiler.regression.JavadocTestMixed">
        1 <testcase name="test036" classname="org.eclipse.jdt.core.tests.compiler.regression.JavadocTest_1_3">
        1 <testcase name="test036" classname="org.eclipse.jdt.core.tests.compiler.regression.JavadocTest_1_4">
        15 (total number of failures)
        

## 2008.02.17 Eclipse 3.3

  * [perryjames] Ran tests of version [409](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=409) ... under Fedora (in ~37 min); results: 0 errors and **14** failures. See ps4:~/p_jame/dev/logs/v409-RunJDTCoreTests 20080217-164526.xml for details. 
  * [[Chalin](PatriceChalin)] Ran tests of version [409](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=403) ... under Cygwin (in ~75 min); results: 0 errors and **14** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080217-133206.xml for details. 
  * [[Chalin](PatriceChalin)] Ran tests of version [403](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=403) ... under Cygwin (in ~75 min); results: 0 errors and **14** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080217-082802.xml for details. 
  * [perryjames] Ran tests of version [403](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=403) ... under Ubuntu (in ~37 min); results: 0 errors and **17** failures. See ps4:~/p_jame/dev/logs/v391-RunJDTCoreTests 20080217-033704.xml for details. 

## 2008.02.16

  * [[Chalin](PatriceChalin)] Ran tests of version [402](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=402) ... under Cygwin (in ~75 min); results: 0 errors and **14** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080216-213834.xml for details. 
  * [perryjames] Ran tests of version [401](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=401) ... under Ubuntu (in ~37 min); results: 0 errors and **17** failures. See ps4:~/p_jame/dev/logs/v391-RunJDTCoreTests 20080216-180858.xml for details. 
  * [perryjames] Ran tests of version [391](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=391) ... under Ubuntu (in ~37 min); results: 0 errors and **17** failures. See ps4:~/p_jame/dev/logs/v391-RunJDTCoreTests 20080216-170243.xml for details. 
  * [[Chalin](PatriceChalin)] Ran tests of version [385](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=385) ... under Cygwin (in ~75 min); results: 0 errors and **14** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20080216-111908.xml for details. 
  * [perryjames] Ran tests of version [376](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=376) ... under Ubuntu (in ~35 min); results: 0 errors and **15** failures. See ps4:~/p_jame/dev/logs/v376-RunJDTCoreTests 20080216-161601.xml for details. 

## 2007.12.28

[[Chalin](PatriceChalin)] Ran tests of version [373](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=373) ... under Cygwin (in ~71 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071228-211958.xml for details. 

## 2007.12.23

[[Chalin](PatriceChalin)] Ran tests of version [372](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=372) ... under Cygwin (in ~71 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071223-084420.xml for details. 

## 2007.12.21

[[Chalin](PatriceChalin)] Ran tests of version [371](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=371) ... under Cygwin (in ~94 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071222-030527.xml for details. 

## 2007.12.19

[[Chalin](PatriceChalin)] Ran tests of version [354](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=354) ... under Cygwin (in ~78 min); results: 1 error and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071219-231858.xml for details. 

## 2007.12.18

[[Chalin](PatriceChalin)] Ran tests of version [350](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=350) ... under Cygwin (in ~75 min); results: 1 error and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071218-221735.xml for details. 

## 2007.12.17

[[Chalin](PatriceChalin)] Ran tests of version [341](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=341) ... under Cygwin (in ~75 min); results: 1 error and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071217-201437.xml for details. 

## 2007.12.16

[[Chalin](PatriceChalin)] Ran tests of version [336](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=336) ... under Cygwin (in ~75 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071216-215400.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [335](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=335) ... under Cygwin (in ~75 min); results: 0 errors and **26** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071216-163333.xml for details. 

## 2007.12.14

[[Chalin](PatriceChalin)] Ran tests of version [334](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=334) ... under Cygwin (in ~73 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071214-212217.xml for details. 

## 2007.12.09

[[Chalin](PatriceChalin)] Ran tests of version [321](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=321) ... under Cygwin (in ~75 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071209-121828.xml for details. 

## 2007.12.08

[[Chalin](PatriceChalin)] Ran tests of version [309](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=309) ... under Cygwin (in ~75 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071208-135326.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [307](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=307) ... under Cygwin (in ~75 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071208-115931.xml for details. 

## 2007.12.07

[[Chalin](PatriceChalin)] Ran tests of version [298](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=298) ... under Cygwin (in 74.7 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071207-180538.xml for details. 

## 2007.12.06

[[Chalin](PatriceChalin)] Ran tests of version [294](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=294) ... under Cygwin (in ?? min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071206-065205.xml for details. 

## 2007.12.05

[[Chalin](PatriceChalin)] Ran tests of version [292](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=292) ... under Cygwin (in ~75 min); results: 0 errors and **27** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071205-062325.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of versionversion [292](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=292) ... under Linux (in ~35 min); results: 0 errors and **18** failures. See ps2:~/chalin/dev/logs/RunJDTCoreTests 20071205-124322.xml for details. 

## 2007.11.19

[[Chalin](PatriceChalin)] Ran tests of version [281](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=281) ... under Linux (in ~35 min); results: 0 errors and **18** failures. See ps2:~/chalin/dev/logs/RunJDTCoreTests 20071119-214009.xml for details. 

## 2007.11.17

[[Chalin](PatriceChalin)] Ran tests of version [271](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=271) ... under Cygwin (in ~75 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071117-105714.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [271](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=271) ... under Linux (in ~35 min); results: 0 errors and **12** failures. See ps2:~/chalin/dev/logs/RunJDTCoreTests 20071117-085045.xml for details. 

## 2007.11.15

[[Chalin](PatriceChalin)] Ran tests of version [270](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=270) ... under Cygwin (in 75.2 min); results: 0 errors and **19** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071115-225130.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [270](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=270) ... under Linux (in 37.0 min); results: 0 errors and **18** failures. See ps2:~/chalin/dev/logs/RunJDTCoreTests 20071115-195621.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [266](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=266) ... under Cygwin (in 76.3 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071116-220751.xml for details. (This was actually run on the 16th, but I preferred to keep the order w.r.t. versions.) 

## 2007.11.14

[[Chalin](PatriceChalin)] Ran tests of version [264](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=264) ... under Cygwin (in 73.1 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071114-221148.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [262](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=262) ... under Linux (in 26.4 min); results: 0 errors and **12** failures. See ps2:~/chalin/dev/logs/RunJDTCoreTests 20071114-094029.xml for details. 

## 2007.11.13

[[Chalin](PatriceChalin)] Ran tests of version [260](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=260) ... under Cygwin (in 76 min); results: 0 errors and **12** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071113-213402.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [258](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=258) ... under Linux (in 31.4 min); results: 0 errors and **12** failures. See ps2:~/chalin/dev/logs/RunJDTCoreTests 20071113-115933.xml for details. 

## 2007.11.08

[[Chalin](PatriceChalin)] Ran tests of version [254](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=254) ... under Cygwin; results: 0 errors and **15** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071108-154557.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of version [251](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=251) ... under Cygwin; results: 0 errors and **6** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071107-213318.xml for details. 

## 2007.11.06

[[Chalin](PatriceChalin)] Ran tests of version [250](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=250) ... under Cygwin; results: 0 errors and **6** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071106-214902.xml for details. 

## 2007.11.01

[[Chalin](PatriceChalin)] Ran tests of version [249](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=249) ... under Cygwin; results: 0 errors and **6** failures. See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071101-213723.xml for details. 

## 2007.10.29

[[Chalin](PatriceChalin)] Ran tests of version [244](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=244) ... under Cygwin; same results as reported on the 25th (namely 9 failures, and no errors). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071029-184758.xml for details. 

## 2007.10.28

A great many thanks to Stephan Herrmann for putting the finger on the problem that has plagued us since June--he had exceeded the system's limit of 128 terminal symbols! 

## 2007.10.26

Today, David Cok, Perry and I reached a point where we can easily reproduce anomalous behavior of the JikesPG.   
[[Chalin](PatriceChalin)] Ran tests of version [242](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=242) ... under Cygwin; same results as reported on the 25th (namely 9 failures, and no errors). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071026-231357.xml for details.   
[[Chalin](PatriceChalin)] Ran tests of a precommit of version [239](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=239) ... under Cygwin; same results as reported on the 25th (namely 9 failures, and no errors). See hs2:~/chalin/dev/logs/RunJDTCoreTests 20071025-234721.xml for details. 

## 2007.10.25

[[Chalin](PatriceChalin)] Ran tests of a precommit of version [234](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=234) ... under Linux; same results as below. See ps4:~/chalin/dev/logs/RunJDTCoreTests 20071025-130712.xml for details.   
[[Chalin](PatriceChalin)] Version [232](http://jmlspecs.svn.sourceforge.net/viewvc/jmlspecs?view=rev&revision=232) of JML4 branches/3.3 and v_772_R33x for JDT test packages; under Linux using 

  * 5.0 as default compliance level and Java 5 (1.5.0.12) as the default compiler 
  * All 78 JML4 tests pass. 
  * 23167 tests, 0 errors, 9 failures; see ps4:~chalin/dev/logs/RunJDTCoreTests 20071025-100229.xml for details. 

(Similar results have been obtained under Windows/Cygwin.) 

## 2007.09.27

[[Chalin](PatriceChalin)] This morning, a few of us here at the DSRG started from a clean build and ran both JML4 (non-null) tests and the JDT tests under Cygwin and Linux and we get the same results; namely 

0 errors   
9 failures 

Of these 9 failures, 5 are unique, the other are duplicates. Note that these are 9 failures which we know about and are working on. Specifically, the tests that fail are: 
    
    <testcase name="test0003" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
    <testcase name="test013" classname="org.eclipse.jdt.core.tests.compiler.regression.BatchCompilerTest">
    <testcase name="test036" classname="org.eclipse.jdt.core.tests.compiler.regression.JavadocTest_1_3">
    <testcase name="test0041" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
    <testcase name="test0034" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
    <testcase name="test0003" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
    <testcase name="test0041" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
    <testcase name="test0034" classname="org.eclipse.jdt.core.tests.compiler.parser.ComplianceDiagnoseTest">
    <testcase name="test036" classname="org.eclipse.jdt.core.tests.compiler.regression.JavadocTest_1_4">
    

* * *

## 2007.09.17

[[Chalin](PatriceChalin)] 

  * W.r.t. current JDT tests that are failing due to "Syntax error on tokens, RequiresKeyword expected instead" ... maybe we need to have a rule of the nature of consumeInvalid...(). 
  * JDT test results for JML4 branches/3.3 and v_772_R33x for JDT test packages; under Linux using 
    * 5.0 as default compliance level and Java 5 as the default compiler 
    * 23167 tests, 0 error, 9 failures (5 unique, others are repeated); see ps4:~chalin/dev/logs/ RunJDTCoreTests 20070917-150828.xml for details. 

* * *

## 2007.09.15

[Cok]   
I have successfully built an update feature+plugins for the current state of JML4 in a local location, installed it into a fresh copy of Eclipse, and it passes a minimal smoke test. There are of course plenty of things that do not work, but the basic update mechanism is working. In particular, the custom version of org.eclipse.jdt.core properly supercedes the Eclipse version by doing nothing more than having the right version number - at least for Eclipse 3.3, 

Some questions for someone with experience managing releases of Eclipse plugins (UCD?): 

\- where shall we put the update site? It needs to publicly available to a browser, and with the ability for the administrator to host a small directory structure. 

\- what policy do we use to manage release numbers in the various features and plugins? What is the purpose of the 'qualifier' suffix on version numbers? What is the easiest way of actually managing release numbers in the features and plugins? 

* * *

## 2007.09.14

[[Chalin](PatriceChalin)] I finally was able to reproduce the test results that we had before the port to SF svn, namely ... 

  * **JDT test results** for JML4 branches/3.3 and v_772_R33x for JDT test packages; under Cygwin using 5.0 as default compliance level and Java 5 (1.5.0_11) as the default compiler 23685 tests, 0 error, 9 failures (5 unique, others are repeated); see `hs2:~chalin/dev/logs/RunJDTCoreTests 20070914-200429.xml` for details. 

The only difference to the usual test setup procedure is that I had to use: 

  * v_772a_R33x for the **org.eclipse.jdt.core.tests.performance**. 
  * v20070723 for **org.eclipse.core.tests.resources**. 
