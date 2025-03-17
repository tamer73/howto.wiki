[Startseite](https://github.com/tamer73/howto/wiki/)

ModSecurity 
Fail2Ban
mod_evasive

/etc/apache2/apache2.conf

<DirectoryMatch "^/.*/(\.git|\.env)">
    Require all denied
</DirectoryMatch>

https://github.com/coreruleset/coreruleset/releases