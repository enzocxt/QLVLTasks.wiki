Welcome to the QLVLTasks wiki!
### alpino2tab
command:
```shell
$ python alpino2tab-v2-LeNC.py -c -c -e'latin-1' -f -a -l -p -r -w BL_20051230_01.alpino.xml > alpino.log 2>&1
```
#### TwNC
##### IndexError (solved)
```
Traceback (most recent call last):
    ...
    sentence = dom.getElementsByTagName("sentence")[0].childNodes[0].data
IndexError: list index out of range
```
Reason: one sentence only has _ROOT_. There is no real sentence in xml (or xml element does not have sentence tag). So when calling _getTokens()_ method, it raises an IndexError.
##### ExpatError
trouw20000520.alpino.xml  
nrc20020215.alpino.xml  
ad20041222.alpino.xml  
These three files have _ExpatError_ but different with the next _ExpatError_. They are caused by incorrect formatted xml elements.

parool20001230.alpino.xml (solved)
```
xml.parsers.expat.ExpatError: not well-formed (invalid token): line 5, column 103
```
This error was caused by special characters like "Belgi�".
The first line of every xml file has the encoding format and the xml.dom.minidom.parseString() method needs this information. So after add this line to every split sentences, the problem is solved. ([web page](https://mail.python.org/pipermail/tutor/2006-November/050757.html))
##### KeyError (solved)
parool20001230.alpino.xml
```
Traceback (most recent call last):
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 463, in <module>
    convert(open(xmlfn), codecs.open(tabfn, 'w', options.encoding))
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 57, in convert
    writeOutput(tokens, index, tabstream)
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 318, in writeOutput
    root = index[i].getAttribute('root').replace(' ','_')
KeyError: 33
```
volkskrant20001228.alpino.xml
```
Traceback (most recent call last):
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 463, in <module>
    convert(open(xmlfn), codecs.open(tabfn, 'w', options.encoding))
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 57, in convert
    writeOutput(tokens, index, tabstream)
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 318, in writeOutput
    root = index[i].getAttribute('root').replace(' ','_')
KeyError: 17
```
volkskrant20001229.alpino.xml
```
Traceback (most recent call last):
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 463, in <module>
    convert(open(xmlfn), codecs.open(tabfn, 'w', options.encoding))
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 57, in convert
    writeOutput(tokens, index, tabstream)
  File "/home/enzocxt/Downloads/alpino2conll/alpino2tab-v2-TwNC.py", line 318, in writeOutput
    root = index[i].getAttribute('root').replace(' ','_')
KeyError: 23
```
##### Possible reason
Take the following sentence as example:  
_De Surinaamse politicus en vakbondsleider Fred Derby , enige overlevende van de Decembermoorden in 1982 , heeft in 1984 tegen journalist Willem Oltmans gezegd dat Desi Bouterse niet aanwezig was bij de executies in Fort Zee landia ._  
The "_Zee_" and "_landia_" were split into two tokens. But in the xml node they compose to be one.  
```xml
<node begin="35" end="36" frame="proper_name(both,'LOC')" id="56" neclass="LOC" num="both" pos="name" rel="mwp" root="Zee landia" word="Zee landia"/>
```
Then during calculation, the number of xml nodes is less than the number of tokens which raises KeyError of index dict.
#### LeNC
DT_20051230_01.alpino.xml
DT_20051231_01.alpino.xml
```
xml.parsers.expat.ExpatError: not well-formed (invalid token)
```
These two files has special characters that could not be parsed by xml parser.
The xQuery model has same problem with these two files.

NB_20051231_01.alpino.xml
```
edition = '_'.join(ed.firstChild.data for ed in art.getElementsByTagName("edition"))
AttributeError: 'NoneType' object has no attribute 'data'
```
#### SoNaR
file-id: WR-P-P-G-0000121440, WR-P-P-G-0000121441.
These two file-ids have no date information in "WR-P-P-G_newspapers.lectinfo.ned.txt".

file id not in meta info: art_hook(time_out)

WR-P-P-G0000999.data.ids.xml
```
ERROR: negative value for head. Skipping input file ../test_data/error/WR-P-P-G0000999.data.ids.xml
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
