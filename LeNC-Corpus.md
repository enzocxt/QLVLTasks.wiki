## File example
Meta data: 
```
<?xml version="1.0" encoding="ISO-8859-1"?>
<!DOCTYPE article.published SYSTEM "PublishedArticle.dtd">
<?conv_version_09?>
<reffile id="NB_20051221_01.ref">
<xmlfile name="tempDir/MED11755369.XML">
...
</xmlfile>
...
</xmlfile>
</reffile>
```
One LeNC file consists of many `<xmlfile>` node:
```
<xmlfile name="tempDir/MED11755369.XML">
<article.published>
<head>
<id scope="vum" issue="051220CHABLIS.ART" pubdate="2005-12-21T01:00:00.000+1:00" title="het_nieuwsblad"/>
<meta>
<section>SPREG</section>
<subsection>SPREG</subsection>
<edition>Waasland</edition>
</meta>
<copyright pubRestriction="unrestricted"/>
</head>
<body>
...
</body>
</article.published>
</xmlfile>
```
Body:
```
<body>
<body.head pageNumber="49">
<headline>
<hl1>
<p>
</p>
</hl1>
</headline>
</body.head>
<body.content>
<body.p pageNumber="49">
<subtitle>
<p>
<alpino_ds version="1.1" alpinoinputfile="NB31255" linenumber="73" parsed="0">
  <sentence>ZAALVOETBAL</sentence>
</alpino_ds>
</p>
</subtitle>
<subtitle>
<p>
<alpino_ds version="1.1" alpinoinputfile="NB31255" linenumber="74" parsed="1">
  <node begin="0" cat="top" end="4" id="0" rel="top">
    <node begin="0" cat="np" end="4" id="1" rel="--">
      <node begin="0" end="1" id="2" pos="num" rel="mod" root="eerste" word="Eerste"/>
      <node begin="1" end="2" id="3" pos="noun" rel="hd" root="zege" word="zege"/>
      <node begin="2" cat="pp" end="4" id="4" rel="mod">
        <node begin="2" end="3" id="5" pos="prep" rel="hd" root="voor" word="voor"/>
        <node begin="3" end="4" id="6" pos="name" rel="obj1" root="Chablis" word="Chablis"/>
      </node>
    </node>
  </node>
  <sentence>Eerste zege voor Chablis</sentence>
  <comments>
    <comment>Q#NB31255.txt_74|Eerste zege voor Chablis|1|1|0.011185779999999982</comment>
  </comments>
</alpino_ds>
</p>
</subtitle>
<p>
<alpino_ds ...>
...
</alpino_ds>
...
</p>
</body.p>
</body.content>
<body.end>
<tagline>
<authortagline>
<p>
<alpino_ds version="1.1" alpinoinputfile="NB31255" linenumber="109" parsed="1">
  <node begin="0" cat="top" end="2" id="0" rel="top">
    <node begin="0" end="1" id="1" pos="UNKNOWN" rel="--" root="dkd" word="dkd"/>
    <node begin="1" end="2" id="2" pos="noun" rel="--" root="dkd" word="dkd"/>
  </node>
  <sentence>dkd dkd</sentence>
  <comments>
    <comment>Q#542|dkd dkd|1|1|0.059922609</comment>
  </comments>
</alpino_ds>
</p>
</authortagline>
</tagline>
</body.end>
</body>
```