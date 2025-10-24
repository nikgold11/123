[![Telegram channel](https://img.shields.io/endpoint?url=https://runkit.io/damiankrawczyk/telegram-badge/branches/master?url=https://t.me/n4z4v0d)](https://t.me/n4z4v0d)
[![works badge](https://cdn.jsdelivr.net/gh/nikku/works-on-my-machine@v0.2.0/badge.svg)](https://github.com/nikku/works-on-my-machine)

# J Checker Jup

### Функции:
* _Поддержка Mnemonic/PKey/Address_
* _Проверка на доступную аллокацию_
* _Проверка на то, сдрейнили-ли безвозвратно ваш кошелек, или нет (смена авторити)_

### data/accounts.txt
- Аккаунты в любом удобном формате (mnemonic/pkey/address)

### data/proxies.txt
- Прокси в любом формате (обязательно в начале строки указывайте тип прокси - http:// https:// socks4:// socks5://)

### data/config.json
- **rpc_url** - адрес ноды Solana. При использовании Proxy можно не менять

Если вам нужны услуги АнтиДрейна - пишите в ЛС ([@thinkingthinkingthinking](https://t.me/thinkingthinkingthinking))  
После работы скрипта будет создано два файла:
- **without_authority.txt** - кошельки, дроп на которых можно спасти, их можете отправить на антидрейн  
- **with_authority.txt** - с этими кошельками уже ничего не сделаешь


