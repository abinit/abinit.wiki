 ====== Buildbot slave matrix ======

The current reference slave is "alps", with reference [builder](builder) "alps_gnu_9.3_openmpi".

 | Name     | Hardware                                              |                                         |           |         | Software        |                                                       |                             |                             |                      | Support                           |                          | 
 | ----     | --------                                              |                                         |           |         | --------        |                                                       |                             |                             |                      | -------                           |                          | 
 | :::      | CPU type\\ `<color #ed1c24>`GPU type`</color>`            | #cores\\ (`<color #22b14c>`#THD`</color>`)* | freq(Ghz) | RAM(Gb) | OS              | compiler                                              | MPI                         | MATH                        | misc                 | purchase                          | S/N                      | 
 | abiref   | Xeon\\ E5-2670v3                                      | 2x12 (`<color #22b14c>`48`</color>`)        | 2.3       | 32      | CentOS 7.9      | gcc7.4/9.5                                            | openmpi-4.0.4\\ mpich-4.0.2 | OpenBLAS                    | ref\\ py36 ve        | `<color #ed1c24>`4/15 5Yrs`</color>`  | HP DL360 G9\\ CZJ520082T | 
 | alps     | Xeon\\ Gold 6230                                      | 2x20 (`<color #22b14c>`80`</color>`)        | 2.1       | 64      | CentOS 8.3      | gcc8.3/9.3/10.2 ifort-19.1.3\\ NAG-7.1\\ intel oneAPI | mpich-3.3\\ openmpi-4.0.5   | OpenBLAS\\ mkl_2020\\  ELPA | py36                 | 6/20 3Yrs                         | HP DL360G10\\ CZ20190LT4 | 
 | atlas    | Xeon\\ E5-2623v4                                      | 2x4 (`<color #22b14c>`16`</color>`)         | 2.6       | 64      | CentOS 7.9      | gcc7.4/9.2 ifort18/19.1                               | openmpi-3.1.3\\ mpich-3.3.2 | OpenBLAS mkl2018            | py37 ve              | `<color #ed1c24>`2017`</color>`       | Supermicro               | 
 | bob      | Xeon\\ E5-2603v3                                      | 2x6 (`<color #22b14c>`12`</color>`)         | 1.6       | 16      | Fedora 23       | gcc5.3\\ gcc7.5                                       |                             | atlas 3.10                  | py37 conda           | `<color #ed1c24>`4/16 4Yrs`</color>`  | Dell R430 PowerEdge      | 
 | buda2    | Xeon\\ Silver 4110 `<color red>`\\ 2*K40+TitanV`</color>` | 2x8 (`<color #22b14c>`32`</color>`)         | 2.1       | 16      | CentOS 7.9      | gcc6.4/8.3 ifort14                                    | openmpi-3 mpich-3.1         | atlas 3.10 Magma1.5 GSL1.14 | cuda 10\\ py36 conda | `<color #ed1c24>`4/18 3Yrs`</color>`  | TDH Supermicro           | 
 | graphene | Xeon\\ E5-2697                                        | 1x12 (`<color #22b14c>`24`</color>`)        | 2.7       | 64      | MacOS 11.5.2    | gcc11.2                                               | openmpi_4.1.1               | OpenBLAS\\ 0.3.17           | MacPorts\\ py36      | `<color #ed1c24>`10/15 3Yrs`</color>` | PowerMac\\ CK82708T1Z9   | 
 | higgs    | Xeon\\ E5-2440                                        | 2x6 (`<color #22b14c>`24`</color>`)         | 2.4       | 32      | Ubuntu 18.04LTS | gcc7.5\\ ifort19.0                                    | openmpi-3.1 mpich-3.2       | mkl 2019                    | py37\\ conda         | `<color #ed1c24>`10/17 3Yrs`</color>` | HP DL360 G8\\ CZJ2511HHR | 
 | max2     | AMD\\ Opteron 6140                                    | 2x8 (`<color #22b14c>`16`</color>`)         | 2.6       | 16      | Slinux 6.10     | gcc5.3\\ gcc6.5                                       | mpich3 3.2                  | ACML6.0                     | py37 conda           | `<color #ed1c24>`07/11 5Yrs`</color>` | HP DL165 G7\\ CZ3126KJC1 | 
 | scope    | AMD\\ EPYC 7502                                       | 2x32 (`<color #22b14c>`128`</color>`)       | 2.5       | 96      | Ubuntu 18.04LTS | gcc7.5\\ ifort19.1                                    | openmpi-4 mpich3-3.3        | mkl 2020                    | py36                 | 6/20 3Yrs                         | HP DL385G10\\ CZJ520082V | 
 | ubu      | Xeon\\ E5-2670v3                                      | 2x12 (`<color #22b14c>`48`</color>`)        | 2.3       | 32      | Ubuntu 16.04LTS | gcc5.3/9.3\\ ifort15/16/17                            | mpich3-3.2                  | mkl11.2                     | py37 conda           | `<color #ed1c24>`4/15 5Yrs`</color>`  | HP DL360 G9\\ CZ20230JW5 | 

*\\ #cores = # of Cores (**hardware** term that describes the number of independent central processing units)\\   `<color #22b14c>`#THD`</color>`  = # of Threads (**software** term for the basic ordered sequence of instructions that can be passed through or processed by a single CPU core)

/* Archives slaves

* paon ProLiant DL380 G6  CZ30505SCJ
*Caption : VM = VirtualMachine under Proxmox 3.x, PB = Produit Blanc
*|  cronos  |  2 Opteron 6276  |  32  |  2.3  |  48  |  CentOS 7.8  |  gcc7.4  |  openmpi-3.1.3  |  mkl 2018  | py37 |  `<color #ed1c24>`2/12 5Yrs`</color>`  | HP DL165 G7\\ CZ32057RYY  |
*|  cronos2  |  2 Opteron 6276  |  32  |  2.3  |  128  |  CentOS 7.7  |  gcc6.5/7.4 ifort19.1  |  openmpi-3.1.3 mpich 3.3.1  |  mkl 2018/2020  | py37 conda |  `<color #ed1c24>`10/14 4Yrs`</color>`  | HP DL165 G7\\ CZ3332L620  |
*|  ibm8  |  2 Power8  |  4  |  3.0  |  16  |  AIX 7.2  |  xlf 15.1  |  |  essl  | py27 |  `<color #ed1c24>`05/16 3Yrs`</color>`  |  IBM Power S824  |
*|  inca  |  AMD 6276  |  12  | |  10  |  CentOS 6.9  |  gcc6.3  |  openmpi-2.1  | |  Py3K  |  `<color #ed1c24>`27/10/14 4Yrs`</color>`  | VM on oban  |
*|buda|2 Xeon X5550 +GPU Tesla 4*C1060|8|2.67|12|CentOS 6.10|gcc4.7/4.9 ifort14|openmpi-1.6 mpich-3.1|atlas3.10 Magma1.5 GSL1.14|CUDA 5.5/6.5|10/09 4Yrs|S3S Supermicro|
*
*|tikal|2 Xeon X5570|8|2.93|12|Slinux 6.10|gcc4.9/5.4 ifort15|openmpi-1.8 mpich-3.1|mkl10.3 mkl11.1| | 10/11 *5Yrs | DELL T5500 |
*/
