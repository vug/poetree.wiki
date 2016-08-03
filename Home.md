# ToDo:
* Design: don't traverse the tree always. Lookup using a table.
  * complete_works = {author: ..., editedAt: ..., poems: [poem1, poem2, ...]}
  * poemN = {id: ..., title: ..., content: ..., createdAt: ..., editedAt: ..., children: [child1, child2, ...]}
  * id2Nodes = Array[selectedPoemIdx][instanceIdx]
  * for each created 
    * clone instance first create the node, newNode. 
    * Then id2Nodes[selectedPoemIdx].push(newNode)
    * Then newNode.id = id2Nodes[selectedPoemIdx].length - 1
  * Maybe, this will deleting harder. instead of an Array[selectedPoemIdx][instanceIdx], have a
    * instanceIdx = Array[selectedPoemIdx].highestKey() + 1;
    * Array[selectedPoemIdx] = {instanceIdx: newNode};
    * newNode.id = instanceIdx;
* Maybe use this diff tool via CDN https://cdnjs.com/libraries/jsdiff


## Done
* UI: Start new Poem button
* UI: show diff
* Calculate diff of node and its parent
* UI: button to delete node and its children
* UI: select to select poem in works
* UI: disable editing of a node with child. (OR, allow editing of childless nodes)
* UI: button to create clone child

# Resources

* [Poetree (Local)](file:///C:/Users/veliu/Documents/GitRepos/poetree/index.html)
* Diff
  * [John Resig - Javascript Diff Algorithm](http://ejohn.org/projects/javascript-diff-algorithm/)
  * [liddiard/text\-diff: Visual JavaScript text diff library\. Node\.js module created from https://code\.google\.com/p/google\-diff\-match\-patch/\.](https://github.com/liddiard/text-diff) (semantic cleanup)
  * [kpdecker/jsdiff: A javascript text differencing implementation\.](https://github.com/kpdecker/jsdiff)
* [Classes \- JavaScript \| MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
* Tree diagram visualization tools
  * [Treant\.js \- javascript library for drawing tree diagrams](http://fperucic.github.io/treant-js/). Needs a JSON where parental relationship has to be declared explicitly.
  * [Springy \- A force directed graph layout algorithm in JavaScript\.](http://getspringy.com/). Draws SVG.
  * [Network Examples](http://visjs.org/network_examples.html). Good! Draws HTML. Trying this.
  * [arbor\.js](http://arborjs.org/)
  * [Basic GoJS Sample](https://gojs.net/latest/samples/basic.html)
* JSON
  * [JSON in JavaScript](http://www.json.org/js.html)