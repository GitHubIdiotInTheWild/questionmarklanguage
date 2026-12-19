# questionmarklanguage

random experiments, half-finished ideas, and stuff i made because i felt like it. like languageFUCK but i care less.

no real structure, no promises, nothing here is "finished". use whatever's useful.

## what's in here

- `java/` - java experiments
- `javascript/` - js scripts
- `typescript/` - ts scripts
- `lua/` - lua experiments and games
- `python/` - python scripts and little tkinter tools
- `misc/` - notes, scratch files, things that don't fit anywhere
- `sites/` - any random websites i might make

(this list will be out of date within a week, just look at the folders)

## running stuff

### python

needs python 3.11+. `tkinter` and `socket` already come with python, you don't pip install them. the only thing you might need is:

```
py -m pip install requests
```

then:

```
py python\whatever.py
```

### lua

needs a lua runtime. if `lua` is on your PATH:

```
lua lua\whatever.lua
```

if not, use the full path to the exe:

```
C:\path\to\lua.exe lua\whatever.lua
```

### javascript

needs [node](https://nodejs.org):

```
node javascript\whatever.js
```

### typescript

needs node too. easiest way to run a file without setting anything up:

```
npx tsx typescript\whatever.ts
```

### java

needs a JDK. for a single file you can just do:

```
java java\Whatever.java
```

(or `javac` then `java` if you want the classic way)

## notes

- things might be broken, that's fine
- if you find a bug you can open an issue, no guarantee i'll fix it
- see [CONTRIBUTING.md](CONTRIBUTING.md) if you wanna add something
