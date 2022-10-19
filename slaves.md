#### Buildbot slave matrix

The current reference slave is "alps", with reference [builder](builder) "alps_gnu_9.3_openmpi".

 | Name  | CPU/GPU | #cores | RAM(Gb) | OS | compilers | MPI | MATH | misc | purchase | S/N |
 | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
  | abiref   | Xeon\\ E5-2670v3                                      | 2x12 48)        | 2.3       | 32      | CentOS 7.9      | gcc7.4/9.5                                            | openmpi-4.0.4\\ mpich-4.0.2 | OpenBLAS                    | ref\\ py36 ve        | _4/15 5Yrs_ | HP DL360 G9\\ CZJ520082T | 
 | alps     | Xeon\\ Gold 6230                                      | 2x20 80)        | 2.1       | 64      | CentOS 8.3      | gcc8.3/9.3/10.2 ifort-19.1.3\\ NAG-7.1\\ intel oneAPI | mpich-3.3\\ openmpi-4.0.5   | OpenBLAS\\ mkl_2020\\  ELPA | py36                 | 6/20 3Yrs                         | HP DL360G10\\ CZ20190LT4 | 
 | atlas    | Xeon\\ E5-2623v4                                      | 2x4 16)         | 2.6       | 64      | CentOS 7.9      | gcc7.4/9.2 ifort18/19.1                               | openmpi-3.1.3\\ mpich-3.3.2 | OpenBLAS mkl2018            | py37 ve              | `<color #ed1c24>`2017       | Supermicro               | 
 | bob      | Xeon\\ E5-2603v3                                      | 2x6 12)         | 1.6       | 16      | Fedora 23       | gcc5.3\\ gcc7.5                                       |                             | atlas 3.10                  | py37 conda           | `<color #ed1c24>`4/16 4Yrs  | Dell R430 PowerEdge      | 
 | buda2    | Xeon\\ Silver 4110 `<color red>`\\ 2*K40+TitanV | 2x8 32)         | 2.1       | 16      | CentOS 7.9      | gcc6.4/8.3 ifort14                                    | openmpi-3 mpich-3.1         | atlas 3.10 Magma1.5 GSL1.14 | cuda 10\\ py36 conda | `<color #ed1c24>`4/18 3Yrs  | TDH Supermicro           | 
 | graphene | Xeon\\ E5-2697                                        | 1x12 24)        | 2.7       | 64      | MacOS 11.5.2    | gcc11.2                                               | openmpi_4.1.1               | OpenBLAS\\ 0.3.17           | MacPorts\\ py36      | `<color #ed1c24>`10/15 3Yrs | PowerMac\\ CK82708T1Z9   | 
 | higgs    | Xeon\\ E5-2440                                        | 2x6 24)         | 2.4       | 32      | Ubuntu 18.04LTS | gcc7.5\\ ifort19.0                                    | openmpi-3.1 mpich-3.2       | mkl 2019                    | py37\\ conda         | `<color #ed1c24>`10/17 3Yrs | HP DL360 G8\\ CZJ2511HHR | 
 | max2     | AMD\\ Opteron 6140                                    | 2x8 16)         | 2.6       | 16      | Slinux 6.10     | gcc5.3\\ gcc6.5                                       | mpich3 3.2                  | ACML6.0                     | py37 conda           | `<color #ed1c24>`07/11 5Yrs | HP DL165 G7\\ CZ3126KJC1 | 
 | scope    | AMD\\ EPYC 7502                                       | 2x32 128)       | 2.5       | 96      | Ubuntu 18.04LTS | gcc7.5\\ ifort19.1                                    | openmpi-4 mpich3-3.3        | mkl 2020                    | py36                 | 6/20 3Yrs                         | HP DL385G10\\ CZJ520082V | 
 | ubu      | Xeon\\ E5-2670v3                                      | 2x12 48)        | 2.3       | 32      | Ubuntu 16.04LTS | gcc5.3/9.3\\ ifort15/16/17                            | mpich3-3.2                  | mkl11.2                     | py37 conda           | `<color #ed1c24>`4/15 5Yrs  | HP DL360 G9\\ CZ20230JW5 | 

* #cores = # of Cores (**hardware** term that describes the number of independent central processing units)

#THD  = # of Threads (**software** term for the basic ordered sequence of instructions that can be passed through or processed by a single CPU core)
