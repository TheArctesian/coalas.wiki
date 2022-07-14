# Welcome to the coalas wiki!

Coalas is aimed mainly at data scientists using python, I made this because pandas could not fulfil my requirements for my own data science paper. Many of my friends also struggled to use Pandas due to its complexity. I aimed to create a CSV library that was both easy to use and could parse a large amount of data. 

I decided to take an `array-based` approach. This means that each header becomes the name of the array, with its contents being the contents of the column. 

For example: 

```
foo,bar,biz
james,lars,kirk
john,paul,george #sorry ringo
gilmour,barret,waters
```

Becomes

```py
foo = ['james', 'john', 'gilmour']
bar = ['lars', 'paul', 'barret']
biz = ['kirk', 'george', 'waters']
```

This can be mutated with standard python array functions, I also created a series of helper functions which can be found in this Wiki. Through this wiki I do reference the file `testData.csv`, this file can be found in the `tests` folder [here](https://github.com/TheArctesian/coalas/blob/main/tests/testData.csv)

## Install

Make sure you have pip installed, can install using any package manager (brew,pacman,dnf,apt,portage...) or via the command

```sh
curl https://bootstrap.pypa.io/get-pip.py | python # or python3
sudo easy_install pip
```

Then install using pip

```sh
pip install coalas
```

## Upgrade

This is recommended to do before you use it, or don't
```sh
pip install coalas --upgrade
```