
We use Grunt which is a javascript task manager to automatically compile the less. Grunt and related tools are installed via npm (node package manager) so it requires node and npm. There are instructions for installing the grunt client here: http://gruntjs.com/getting-started 

The install config files are located in curiositymachine/static
from this directory you should be able to install the node project with the command "npm install"

using the command "grunt" will compile all the less
using the command "grunt watch" will watch all the less files and compile them when they change which is useful when editing files.

then compile any time you make changes and check both the css and less files in.

Make sense?