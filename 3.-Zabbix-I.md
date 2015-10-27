První nastavení

Po prvním přihlášení pod výchozím účtem je vhodné založit nového uživatele nebo alespoň změnit heslo existujícímu uživateli admin. V našem případě provedeme oba kroky- jak změnu původního hesla, tak vytvoření nového uživatele. V praxi je často nutné mít více než jeden účet. I z bezpečnostního hlediska je žádoucí, aby měl uživatel, který pouze data vyhodnocuje oprávnění jen k náhledu. Podívejme se nyní na vytvoření nového uživatele a nastavení práv.

Založení nového uživatele a nastavení oprávnění

Zabbix umožňuje u každého uživatele nastavit velmi detailní oprávnění a přiřazení do skupiny nebo více skupin. Je možné definovat skupiny, které budou mít oprávnění k náhledu/editaci jen některých částí Zabbixu. Můžeme mít např. skupinu Dohled, Správa_PC, Správa_Serverů a každé definovat jiné oprávnění. V reálném nasazení se definují oprávnění uživatele dle určité hierarchie a míry kompetencí. Založení a nastavení uživatele probíhá dle následujících kroků.

Administration -> Users

Po vyplnění základních informací o uživateli je možné nastavit lokalizaci prostředí (k dispozici je také čeština), grafické schéma prostředí, časové prodlevy pro automatické odhlášení a obnovu stránek. Dále je možné nastavit výchozí adresu stránky po přihlášení a počet zobrazovaných řádků na stránku. Při tvorbě účtu je možné nastavit v záložce Media pro každého uživatele službu pro notifikaci. Medium v dohledovém systému Zabbix má význam doručovatele alarnů k uživateli prostřednictvím vybrané služby nebo více služeb. K dispozici jsou následující možnosti doručování:

Jabber : notifikace pomocí tzv. Instant messaging. Vyžaduje existující účet
Email : nejpoužívanější forma notifikace. Vyžaduje externí SMTP server s existujícím účtemm
SMS : oficiálně podpora pouze GSM modemů připojených přes sériový port. Lze také použít externí nástroj gnokii viz následující návod
Ez Texting :komerční služba sloužící k posílání krátkých textových zpráv (v době psaní článku je možné používat pouze v USA nebo Kanadě)
Externí skript : možnost využití externího skriptu / nástroje pro notifikaci. Podrobné používání si vysvětlíme později

Zjistit jak dohlížet na wireless přes open wrt