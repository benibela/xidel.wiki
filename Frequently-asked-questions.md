# Frequently asked questions

## Effective deletion of nodes

How do I delete the div from

    <div>
        <span>I want to keep this</span>
        <div class="I_want_to_delete_this">
            <span>blah< blah/span>
        </div>
        <span>I want to keep this too</span>
    </div>

to get something like

    <div>
        <span>I want to keep this</span>
        <span>I want to keep this too</span>
    </div>

?

All data is immutable, so you cannot delete something from a document, but you can create a new document without these nodes.

For example using  the transform function

   xidel xx.xml --xml -e 'let $delete := //div[@class="I_want_to_delete_this"] return transform(/, function($e){ if ($delete[$e is .]) then () else $e})' 

or

    xidel xx.xml --xml -e 'let $delete := //div[@class="I_want_to_delete_this"] return transform(/, function($e){ $e[not($delete[$e is .])]})' 
