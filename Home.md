## Download

```
$ git clone https://github.com/jungsikchoi/IOzone-mmap.git
```

## Compile

```
$ cd IOzone-mmap
```
```
$ make linux-AMD64
```

## Run
Populate-mmap
```
$ ./iozone -r 4K -s 256K -i 0 -i 1 -B -+n -+Q
```

map-ahead mmap
```
$ ./iozone -r 4K -s 256K -i 0 -i 1 -B -+n -+R
```

asynchronous map-ahead mmap
```
$ ./iozone -r 4K -s 256K -i 0 -i 1 -B -+n -+Y
```