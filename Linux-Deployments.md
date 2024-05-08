# Different distros

You will need the file `clojure.aliases.sh` located at the link below;

[Link to clojure-aliases.sh](https://github.com/CombinedArmsCD/BeginningClojureEnv/blob/main/src/linux-bash-aliases/clojure-aliases.sh)

## Debian

Setting up Bash quick commands

- Use the `/etc/profile.d` directory to still place the `clojure.aliases.sh` file.
- Place the following in your ~/.bashrc file (at the end)

~~~
## Customization for clojure aliases
for i in /etc/profile.d/clojure*.sh ; do
  if [ -r $i ] ; then
    . $i
  fi
done
unset i
~~~


## CentOS / Oracle Linux

There is no requirement to include in the `~/.bashrc` file (though you could do this to be certain it will work)
