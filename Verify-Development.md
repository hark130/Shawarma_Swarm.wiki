# VERIFY DEVELOPMENT PRIOR TO MERGE
* [ ] Unit testing (if applicable)
* [ ] Functional testing (if applicable)
* [ ] ```valgrind -v --leak-check=full --track-origins=yes ./development_binary.exe```
* [ ] Update the wiki
* [ ] Add a synopsis to the [Releasable Products](Releasable-Products) wiki page
* [ ] Add an entry to the top-level [README](https://github.com/hark130/Shawarma_Swarm/README.md)
* [ ] Disable all DEBUG macros
    * [ ] Comment out ```#define HARKLE_DEBUG``` in Harklerror.h
* [ ] Merge development into master
* [ ] Tag a version (optional)