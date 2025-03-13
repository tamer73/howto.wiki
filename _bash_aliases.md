'''
###########
# [ Git ] #
###########
alias st='echo "
Git Status der Zuletzt veränderten Dateien
------------------------------------------
$(date)
" && git status -s | while read mode file; do [ -e "$file" ] && echo "$mode $file $(stat -c %y "$file")"; done | sort -k3,3 -k4,4 -k5,5 | while read mode file year time tz; do echo -e "$mode \e[1;34m$file\e[0m $year $time $tz"; done && echo "
------------------------------------------
Ende des Git Status
$(date)
"'
#############################
# [ System und Sicherheit ] #
#############################
alias lpkg='(echo "Zuletzt installierte Anwendungen:"; echo; ls -lt /var/lib/dpkg/info/ | grep \.list$) | ccze -A | less -R'
alias sst='echo "
Liste aller aktiven ssh Verbindungen
------------------------------------------
" && sudo ss -tnp | grep "ESTAB.*sshd" | while read line; do ip=$(echo $line | awk "{print \}" | rev | cut -d: -f2- | rev); pid=$(echo $line | grep -oP "pid=\d+" | cut -d= -f2 | head -n 1); if [ -n "$pid" ]; then start_time=$(ps -p $pid -o lstart= 2>/dev/null); echo -e "\e[32mIP: \e[1;34m$ip\e[0m - \e[32mPID: \e[1;35m$pid\e[0m - \e[32mVerbunden seit: \e[1;36m$start_time\e[0m"; fi; done && echo "
------------------------------------------
$(date)
"'
alias ban='sudo tail -f /var/log/fail2ban.log | ccze -A'
alias rustscan='docker run -it --rm --name rustscan rustscan/rustscan:2.1.1'
alias mmu='echo "
Top Ten nach Cpu Auslastung
------------------------------------------
$(date)
" && ps -eo pid,cmd,%mem --sort=-%mem | head | ccze -A'
# [ Wartung ]
alias ww='cd /var/www/html'
alias lrt='php artisan route:list'
alias clc='php artisan optimize:clear && npm run build'

###########
# [ LOG ] #
###########
alias lrr='echo "----------------------------------------
Laravel Error Log von $HOSTNAME
----------------------------------------
" && sudo tail -f /var/www/html/storage/logs/laravel.log | ccze -A'
alias err='lnav /var/www/log/dev-error.log /var/www/log/error.log'
alias acc='lnav /var/www/log/dev-access.log /var/www/log/access.log'
'''