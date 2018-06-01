# Welcome to the asynchronous external merge sort wiki!
                   
 **Asynchronous external merge sort** is a efficient java program to sort very large files in limited memory. Here input file is split into multiple files and these individual files are sorted in main memory and written back. Then this individual files are compared to each other and then written in sorted order in final output file. Here I am using java executors to create thread pool and this thread pool have threads to sort individual files.


## usage

### maven dependency 
`<dependency>`


      `<groupId>com.binu</groupId>`

      `<artifactId>external-asynchronous-merege-sort</artifactId>`

      `<version>1.0-SNAPSHOT</version>`
`</dependency>`

### code usage 
`ExternalAsynchronousSortUtil.performSort(input,output,temporarySortDirectory,condition);`

`input` Input file name (String)

`output` Output file name (String)

`temporarySortDirectory` where the temp files are created

`condition` Condition on how to be sorted. (`java.util.Comparator` interface)
