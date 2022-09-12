Some ideas on features to add in no particular order.

* Make job adverts into a special kind of post 
  * tagged on to the top of the Join page
  * automatically marked as out of date when the deadline has passed
* Improve the publications page
  * include TOC graphic if there is one
  * highlight authors
  * separate bib files
  * host/provide PDFs
* Publications page: think about whether [bibble](https://github.com/sampsyo/bibble) is still good enough. Current snags:
  * journals are called "venues" 
  * bibble uses [pybtex](https://pybtex.org/), which is supposed to be able to handle Unicode, but bibble doesn't output Unicode correctly.
    * current workaround is to use [pylatexenc](https://pylatexenc.readthedocs.io/en/latest/latex2text/)
* make a personal page for each lab member, see [collections](https://jekyllrb.com/docs/step-by-step/09-collections/)
  * will have to make separate .md files for each lab member if using collections
