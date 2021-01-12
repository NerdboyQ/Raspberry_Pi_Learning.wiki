## Git environment 

Naturally the linux terminal does no display the git branch that the user is currently in, but the following lines
can be added tot he .bashrc file found in the system root directory (~/): 

```
# enable git branch display
git_branch() {
  git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}
```

by default, there is an area in the file that contains color settings for the terminal text. Edit the area to appear as the following:
```
if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w \[\033[00;32m\]$(git_branch)\[\033[00m\] \$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$'
fi
unset color_prompt force_color_prompt
```

There are certain git visual tools that help track the repository history:   
` sudo apt-get install gitk `   
` sudo apt-get install gitg `

Both gitg & gitk are great resources; gitg is has a slightly cleaner UI while gitk has more flexibility with display options.
#### gitg
![gitg example](https://github.com/NerdboyQ/Raspberry_Pi_Learning/blob/master/resources/gitg_example.png)

#### gitk
![gitk example](https://github.com/NerdboyQ/Raspberry_Pi_Learning/blob/master/resources/gitk_example.png)
  >NOTE : The image above is gitk in darkmode. For that setup [click HERE](https://draculatheme.com/gitk). 