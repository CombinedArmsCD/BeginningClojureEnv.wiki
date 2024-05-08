# Different distros

## Debian 

Setting up Bash quick commands

- Use the `/etc/profile.d` directory to still place the `clojure.aliases.sh` file.
- Place the following in your ~/.bashrc file (at the end)


```## Customization for clojure aliases
```for i in /etc/profile.d/clojure*.sh ; do
  ```if [ -r $i ] ; then
    ```. $i
  ```fi
```done```
```unset i```



## CentOS / Oracle Linux