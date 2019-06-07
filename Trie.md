### Trie (Prefix Tree)

A Trie is a special form of a Nary tree. **Typically, a trie is used to store strings**. Each Trie node represents a string (a **prefix**). Each node might have several children nodes while the paths to different children nodes represent different characters. And the strings the child nodes represent will be the origin string represented by the node itself plus the character on the path.

Here is an example of a trie:

![](https://i.imgur.com/XPO1nh0.png)

### Insert

![](https://i.imgur.com/YhLTOkP.png)
![](https://i.imgur.com/6PSUa5B.png)

#### pseudo-code

```
1. Initialize: cur = root
   // [b,a,d]
2. for each char c in target string S:
	// if [a] does not have a child [b]
3.      if cur does not have a child c:
            // a.children[b] = new Trie
4.          cur.children[c] = new Trie node
5.      cur = cur.children[c]
6. cur is the node which represents the string S
```

