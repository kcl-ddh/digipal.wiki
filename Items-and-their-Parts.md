The Item is central to the DigiPal database. Essentially, an Item corresponds to a physical object such as a manuscript book. Item here draws on the definition from FRBR:

> The entity defined as _item_ is a concrete entity. It is in many instances a single physical object (e.g., a copy of a one-volume monograph, a single audio cassette, etc.). There are instances, however, where the entity defined as _item_ comprises more than one physical object (e.g., a monograph issued as two separately bound volumes, a recording issued on three separate compact discs, etc.). (FRBR [Section 3.2.4](http://archive.ifla.org/VII/s13/frbr/frbr_current3.htm#3.2))

In a historical context, however, the single physical object is often not stable: a book may have been broken into parts, parts of one book bound with those from another, and so on. For this reason we distinguish between the HistoricalItem and the CurrentItem. The **Current Item** is defined to be the object as it exists today, as defined by the library or archive in which it is preserved. In short, it is what you ask for if you go to the library and want to see it. In contrast, the **Historical Item** corresponds to the object as it was at some point in the past. Often this will correspond to a catalogue entry, and in general the HistoricalItem is the one that we are interested in. The **Item Part** is then the maximum possible unit that allows us to map from HistoricalItem to Current Item. It is similar to the 'codicological unit' as defined in Muzerelle's _[Vocabulaire Codicologique](http://vocabulaire.irht.cnrs.fr/)_ but corresponds more to what was or is bound together now, rather than what may or may not have been produced at the same time.

The simplest example is a book which still today takes essentially the same form that it did when it was first produced. In this case there will be one Current Item record describing its current location, one Historical Item record containing the details of its production, and one Item Part to join them together. An example is Antwerp, Plaintin-Moretus Museum M.16.2 (the Current Item), which contains a copy of Boethius' _De Consolatione_ attributed tentatively to Abingdon (the Historical Item). 

A more complex example is Cambridge, Corpus Christi College MSS 162 and 178. Originally there were three manuscripts: one book of homilies and related material (Gneuss No. 50), a manuscript containing Ælfric's _Hexameron_ and other works (Gneuss no. 54), and a bilingual _Rule_ of St Benedict (Gneuss No. 55). These three are therefore Historical Items. However, the second of the three was split into two parts. One part was bound with the bilingual _Rule_, and the other part was inserted into the middle of the homiletic volume. We therefore have two volumes today, CCCC 162 and CCCC 178. These are both Current Items, insofar as they each form distinct volumes and can be request as such from the library today. There are also four distinct codicological units – the homiletic volume, the _Rule_, and the two parts of the _Hexameron_ – and these in turn correspond to Item Parts. In summary, then, there are:


* Two Current Items: CCCC 162 and CCCC 178
* Four Item Parts: 
  1. CCCC 162, pp. 1–138 and 161–564
  1. CCCC 162, pp. 139–60
  1. CCCC 178, pp. 1–270
  1. CCCC 178, pp. 287–457
* Three Historical Items: 
  1. Homilies (Gneuss no. 50), comprising what today is CCCC 162 pp. 1–138 and 161–564
  1. _Hexameron_ etc. (Gneuss no. 54), comprising what today is CCCC 162 pp. 139–60 + CCCC 178 pp. 1–270
  1. Bilingual _Rule_ (Gneuss no. 55), comprising what today is CCCC 178, pp. 287–457

This can be represented in the following diagramme:

![](http://www.digipal.eu/static/doc/Item%20ER%20Diagram.jpg?raw=true)

_Peter Stokes_