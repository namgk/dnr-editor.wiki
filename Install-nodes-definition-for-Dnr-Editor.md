# Why?

Dnr-Editor only needs to work with node definition (type, name, input, output etc). When adding new node to Dnr-Editor, one has to install the node fully, normally via npm install.

This installs the whole node code which includes all dependencies and possibly requires compilation of sources. 

We don't need this for the Dnr-Editor as the nodes are never executed.

# Solution

Using 'npm pack <node name>' to download the node package and extract it to the node folder (eg ~/.node-red/node_modules) where Dnr-Editor picks them up while running.

Dnr-Editor comes with a handy shell script for this purpose, called dnr-node-install.sh.

Example usage:

```
cp dnr-node-install.sh ~/.node-red
cd ~/.node-red
./dnr-node-install.sh node-red-contrib-sensortag
```