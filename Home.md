Welcome to the QLVLTasks wiki!
### alpino2tab
command:
```shell
$ python alpino2tab-v2-LeNC.py -c -c -e'latin-1' -f -a -l -p -r -w BL_20051230_01.alpino.xml > alpino.log 2>&1
```
error:
```
converting ../test_data/error/BL_20051230_01.alpino.xml to BL_20051230_01.alpino.conll
Traceback (most recent call last):
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-LeNC.py", line 541, in <module>
    convert(open(xmlfn), codecs.open(tabfn, 'w', options.encoding))
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-LeNC.py", line 84, in convert
    auttags += [authorsentence]
UnboundLocalError: local variable 'authorsentence' referenced before assignment
```
