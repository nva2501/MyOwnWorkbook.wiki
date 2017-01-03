1. str  : Strings are immutable. Once you assign the object you cant modify. can be assigned by single or double quotes but it has to be consistance.
          Strings with Newline can be done by two way.
				1. Multiline strings :  use """   <multiline >   ...   """
				2. Escape sequance: use escape(back splash)  \ to determine.
		a = 'value'		
		row sting to help on windows to elimanate multiple \. 
        use a = r'string value to assign'
		
        \n   : universal new line.  
         		  
        bytes  :  b'data'  or b"data"  

        str has importan mathod ".join" and ".split"
			Example: "".join(['high', 'way', 'man'])		
		str has importan mathod ".partitioin"	
		 Example: defarture, seperater, arrival = "London:Edinburgh".partition(':')
		 
		str has importan mathod format()
        		

2.  list : mutable sequance of objects  
          can be deliminated by [] and seperated by ,  
		  example: [1, 2, 9]   or a = ["apple", "orange", "banana"]
		  a[1] results 'orange'
		  s = [2, 15, 30, 60, 80]
		  s[1:3]  results ['15, '30', '60']
		  s[1:-1]   results ['15, '30', '60']
		  s[3]      results  ['2, '15', '30']   
          full_slice = s[:]		results full_slice  in  ['15, '30', '60', '80']
		  p = [ [1, 2], [6,9] ]
		  
		  Repeat list using the * operator 
		   Example:  c = [21, 5]
		             d = c * 4  result [21, 5, 21, 5, 21, 5, 21, 5, 21, 5]
		  
		  
3.  dict : Mutable mappings of keys to value.
           can be delimiated by {}  and seperated by ,  and key value by :
		   example:  d = {'key1': 'value1', 'key2': 'value2'...................}
		   retrieved by:  d['key1']
		   empty dictionary created by empty {}
		   Example: d = {}
		   
		   
4. Tuple : Arbitory(heterogeneous) immutable sequance of object.
         t = ("Norway", 4.382, 6)
		 
		 can be retrieved by square braket example" t[1]
		 
		 to create single element tuple use "," (comma) at the end to deferanciate between string object.
		 Example: t = (123,)
		 
		 empty tuple can be defined as t = ()
		 varify type(t)
		 
		 tuple(1, 3, 7, 8)
		 
		 can be used for "in" and "not in"
		 
		 tuple unpacking.
		 
		 

5.  Range: arithmatic progression of integer ...uswallly supplied with end value 
         range(5)   stop value
			result ...  0,1,2,3,4
		 range(5, 10)   start and stop value
		    result ...  5,6,7,8,9
		 range(10, 20, 2)    start, stop and step value.
		    result ....   10,12,14,16,18
			
			
         

6.  Set  : Unordered collection of unique, immutable objects  ( duplicates are discarded)
         
		  p = {6, 28, 489, 8128, 3335550837}
		  type(p)  results <class set>
          
		  empty set is created as below.
		  p = set()
		  
		  set union, example: s.union(t)                 -- commutative (ie. validation of it can be check ==  results true)
		  set intersection example: s.intersection(t)    -- commutative    
		  set difference example: s.difference(t)   -- non-commutative
		  set symmentic Difference   example: s.symmentic_difference(t)  -- commutative
		  
		  is subset method example: s.issubset(t)
		  is superset method example: s.issuperset(t)
		  disjoint example: s.isdisjoint(t)
		  
		  

Collection protocols

Protocol  :  Implementing collection.

container 		 :str, list, range, tuple, bytes, set, dict
sized     		 :str, list, range, tuple, bytes, set, dict
lterable  		 :str, list, range, tuple, bytes, set, dict
sequance  		 :str, list, range, tuple, bytes
Mutable sequance :list
Mutable set      :set
Mutable Mappling :dict




		
7. len    : Build it len function give you length of object  (ie number of object)		
		   


8.  List comprehensions

    [expression(item) for item in iterable]
    Example:
          words =  "This is a test".split()
          [len(w) for w in words]		  
set comprehensions...use curlibraces..
    {expression(item) for item in iterable}

dictionary comprehensions
    {key_expression:value_expression for item in iterable}

optional filltering ..
     [expression(item) for item in iterable  if predicte(item)]
	 
9. class
    
	
	Method : A fuction defined within a class
	Instance Method : fuctions which can be called on object
	self :  The first argument of all instance method
	
	
10.

The "self" parameter is a Python convention. "self" is the first parameter passed to any class method. Python will use the "self" parameter to refer to the object being created.

11.

__init__ function is used to initialize the objects it creates. init is short for "initialize". __init__() always takes at least one argument, self, which refers to the object being created. __init__() function sets up each object the class creates. 

12. pip freeze > requirements.txt
    Above command will saves your project dependencies in requirements.txt
	includes correct version
	
	pip install -r requirements.txt
	above command install all packages listed in requirements.txt

13 

import sys
sys.path

14. download get-pip.py 
python get-pip.py


15 pip install <packagename>
   pip install <packagename>==1.0
   pip install '<packagename>>=2.1'
   
16 pip uninstall <packagename>   
pip list   ( list out all the packages currently installed
pip show <packagename>
pip search query  ( search for query)


17 cheese Shop : http://pypi.python.org
18 pip freeze  > requirements.txt (save project dependencies in requirements.txt )
   pip install -r requirements.txt ( installs all dpendencies in requirements.txt)



16. create virtual environmnet.  ( Always keep virtualenv and actual project source in diffrent directory)

17. pip install virtualenv
mkdir ~/.virtualenvs	
cd 	.virtualenvs
virtualenv amaze (amaze,  is just name of your virtualenv.. you can use any name)
. amaze/bin/activate
pip install pylint    ( installing the module in virtual env) Note: pylint module find error in our code
deactivate   ( to deactivate the virtual env)


workon ( command give you list of vartual environment) it is virtualenvwrapper

workon <virtualenv >  deactive current actived project, activates switching project virtual evn and switch to new virtual environemt directory

mkvirtualenv, rmvirtualenv ( create & remove virtualenv)

pip install virtualenvwrapper
vi .profile  and following two line.

	export PROJECT_HOME=$HOME/dev
	source /usr/bin/virtualenvwrapper.sh

cd /cygdrive/c/nakbari_workspace/PythonWS/dev/test2
mkvirtualenv test2
deactivate
cd ~	
workon test2	
cd to project directory( example /cygdrive/c/nakbari_workspace/PythonWS/dev/test2)
setvirtualenvproject  ( bind an existing project ot virtualenv)

cd ~
mkproject <projectname>    ( Creates project and a virtualenv and bind them)
 
================

pylint  <python package or module>

pylint --help

pylint-gui

pylint -r n amaze   ( -r n shows only message)
inside the code to remove the warning # pylint: disable=<message you get from above command while running on command prompt>

pylint --generate-rcfile > pylintrc    ( Generataes a pylint config file)
pylintrc in cwd, home directory or per package 

====================================

python Debuger

put below two line in your fuction or module from where it is failing.
import pdb
pdb.set_trace()

l  ( list current line + 10 line )
n next execute line
h help
s step in to function
r return ( step out of function)
w where ( current stack trace)
c continue
b brake point

h b  ( help for brake point)


======================


sphinx   ( Document your code pep 257)

akbari@WW720L20604B ~/dev/amaze
$ workon amaze
(amaze) 
nakbari@WW720L20604B ~/dev/amaze
$ mkdir docs
(amaze) 
nakbari@WW720L20604B ~/dev/amaze
$ cd docs/
(amaze) 
nakbari@WW720L20604B ~/dev/amaze/docs
nakbari@WW720L20604B ~/dev/amaze/docs
$ sphinx-quickstart 
Welcome to the Sphinx 1.4.6 quickstart utility.

Please enter values for the following settings (just press Enter to
accept a default value, if one is given in brackets).

Enter the root path for documentation.
> Root path for the documentation [.]: 

You have two options for placing the build directory for Sphinx output.
Either, you use a directory "_build" within the root path, or you separate
"source" and "build" directories within the root path.
> Separate source and build directories (y/n) [n]: amaze
* Please enter either 'y' or 'n'.
> Separate source and build directories (y/n) [n]: 

Inside the root directory, two more directories will be created; "_templates"
for custom HTML templates and "_static" for custom stylesheets and other static
files. You can enter another prefix (such as ".") to replace the underscore.
> Name prefix for templates and static dir [_]: 

The project name will occur in several places in the built documentation.
> Project name: amaze
> Author name(s): Nitin Akbari

Sphinx has the notion of a "version" and a "release" for the
software. Each version can have multiple releases. For example, for
Python the version is something like 2.5 or 3.0, while the release is
something like 2.5.1 or 3.0a1.  If you don't need this dual structure,
just set both to the same value.
> Project version: 0.1
> Project release [0.1]: 

If the documents are to be written in a language other than English,
you can select a language here by its language code. Sphinx will then
translate text that it generates into that language.

For a list of supported codes, see
http://sphinx-doc.org/config.html#confval-language.
> Project language [en]: 

The file name suffix for source files. Commonly, this is either ".txt"
or ".rst".  Only files with this suffix are considered documents.
> Source file suffix [.rst]: 

One document is special in that it is considered the top node of the
"contents tree", that is, it is the root of the hierarchical structure
of the documents. Normally, this is "index", but if your "index"
document is a custom template, you can also set this to another filename.
> Name of your master document (without suffix) [index]: 

Sphinx can also add configuration for epub output:
> Do you want to use the epub builder (y/n) [n]: n

Please indicate if you want to use one of the following Sphinx extensions:
> autodoc: automatically insert docstrings from modules (y/n) [n]: y
> doctest: automatically test code snippets in doctest blocks (y/n) [n]: 
> intersphinx: link between Sphinx documentation of different projects (y/n) [n]: 
> todo: write "todo" entries that can be shown or hidden on build (y/n) [n]: 
> coverage: checks for documentation coverage (y/n) [n]: 
> imgmath: include math, rendered as PNG or SVG images (y/n) [n]: 
> mathjax: include math, rendered in the browser by MathJax (y/n) [n]: 
> ifconfig: conditional inclusion of content based on config values (y/n) [n]: 
> viewcode: include links to the source code of documented Python objects (y/n) [n]: 
> githubpages: create .nojekyll file to publish the document on GitHub pages (y/n) [n]: 

A Makefile and a Windows command file can be generated for you so that you
only have to run e.g. `make html' instead of invoking sphinx-build
directly.
> Create Makefile? (y/n) [y]: 
> Create Windows command file? (y/n) [y]: 

Creating file ./conf.py.
Creating file ./index.rst.
Creating file ./Makefile.
Creating file ./make.bat.

Finished: An initial directory structure has been created.

You should now populate your master file ./index.rst and create other documentation
source files. Use the Makefile to build the docs, like so:
   make builder
where "builder" is one of the supported builders, e.g. html, latex or linkcheck.

(amaze) 
nakbari@WW720L20604B ~/dev/amaze/docs
$ ls
_build	_static  _templates  conf.py  index.rst  make.bat  Makefile
(amaze) 
nakbari@WW720L20604B ~/dev/amaze/docs
$ vi index.rst 
(amaze) 
nakbari@WW720L20604B ~/dev/amaze/docs
$ make html
sphinx-build -b html -d _build/doctrees   . _build/html
Running Sphinx v1.4.6
making output directory...
loading pickled environment... not yet created
building [mo]: targets for 0 po files that are out of date
building [html]: targets for 1 source files that are out of date
updating environment: 1 added, 0 changed, 0 removed
reading sources... [100%] index                                                                                                                                                                                   
looking for now-outdated files... none found
pickling environment... done
checking consistency... done
preparing documents... done
writing output... [100%] index                                                                                                                                                                                    
generating indices... genindex
writing additional pages... search
copying static files... done
copying extra files... done
dumping search index in English (code: en) ... done
dumping object inventory... done
build succeeded.

Build finished. The HTML pages are in _build/html.
(amaze) 
nakbari@WW720L20604B ~/dev/amaze/docs


in index.rst   ( rst stands for restructuretext) file following is used 
*bababbab* for italic
**blabla* for highlighted italic 

 ::  to end current parepgraph 
 blnk line 
   code
 blan line
 
`urlname <hyper line>`_ 

``code ``  (in line code)

.. means the paragraph is comment

bulletes can be placed by - + or *

:ref: is keyworkd

example in you index.rst

:ref:`target`     api is the api.rst file

The api.rst file will have first line as below
.._target:




structure        target                     reference

function        .. function:: name          :func:`name`
method          .. method:: name 		    :meth:`name`
class           .. class:: name 			:class:`name`
module          .. module:: name            :module:`name`   



auto can be adde to read the module, class method or function
like as below

.. autoclass:: name
.. autofunction::  name
.. automethod:: name
.. automodule:: name

autoclass & automodules has member to include pulblic members with docstring as below

.. autoclass:: name
    :members:  (all publin member with docstings)
	:members:  width,height
	

while addingn auto update the conf.py ( check the conf.py for more details)

make sure to activate the extension can be done by quickstart script (sphinx-quickstart ) and fix the path in conf.py

below are documentation can be used for more info
reStructuredText home page 
Sphinx Documentation
reStructuredText Primer
autodoc Extension
=============================================================================================


A. packaging with setuptools
B. uploading to pipy repo
C. distributioing as a staqndalone executable


A. packaging with setuptools  add file called setup.py with following command
			from setuptools import setup
			
			setup(name='amaze',
				  version='0.1',
				  discription='Maze generation',
				  author='Nitin Akbari',
				  package=['amaze', 'amaze.demo'],
				  entry_points={
				      'console_scripts': [
					       'amaze_demo=amaze.demo.tkdemo:main',
					   ],
				  },	   
			)
			
			__author__ = 'Nitin Akbari'
	
install_requires for dependencies inside setup.py

workon amaze
python setup.py sdist


look for sample project at below url
https://github.com/pypa/sampleproject

python setup.py bdist_wheel  ( need to install package wheel, faster installation )
python setup.py register  ( to register inside pipy repo )
python setup.py sdist upload  ( to upload the your package )

py2exe  (creates windows installer)
py2app  (mack os applicaiton )
pyinstaller (supports multiple platform)

setuptools documentation
