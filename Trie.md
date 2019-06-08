### Maximum XOR of Two Numbers in an Array

![](https://i.imgur.com/57M0ZF1.png)

![](https://i.imgur.com/Ba8tsHc.png)

### Add and Search Word - Data structure design

![](https://i.imgur.com/i4tDIWc.png)

![](https://i.imgur.com/CPvYxly.png)

### Replace Words

![](https://i.imgur.com/lDmW2TA.png)

#### Brute Force

![](https://i.imgur.com/AgOxi7D.png)


### Map Sum Pairs

![](https://i.imgur.com/OiQ4tWh.png)

![](https://i.imgur.com/466Hrli.png)

### Code, Implementation

![](https://i.imgur.com/yVuSSdS.png)

### Trie (Prefix Tree)

A Trie is a special form of a Nary tree. **Typically, a trie is used to store strings**. Each Trie node represents a string (a **prefix**). Each node might have several children nodes while the paths to different children nodes represent different characters. And the strings the child nodes represent will be the origin string represented by the node itself plus the character on the path.

Here is an example of a trie:

![](https://i.imgur.com/XPO1nh0.png)

### Insert

![](https://i.imgur.com/YhLTOkP.png)
![](https://i.imgur.com/6PSUa5B.png)

#### pseudo-code

```
1. Initialize: node = root
// [b,a,d]
2. for each targetChar in targetString
	// if [a] does not have a child [b]
3.      if node.children[targetChar] === null
	    // a.children[b] = new Trie
4.          node.children[targetChar] = new Trie node
5.      node = node.children[targetChar]
6. node is the node which represents the targetString
```

### Search

![](https://i.imgur.com/SwrRn7k.png)

#### pseudo-code

```
1. Initialize: node = root
// [b, a]
2. for each targetChar in targetString 
3.      if node does not have a child targetChar:
4.          return false;
5.      node = node.children[targetChar]
6. return true;
```


