#### Requerimentos
1. Linux 
2. VPS + Masternode
3. Python >= 2.7

#### Instale as dependências

No terminal do linux execute:
```
sudo apt-get update
sudo apt-get -y install python-virtualenv virtualenv git
```

#### Baixe e Instale o Sentinel

Ainda no terminal execute:
```
cd ~
git clone https://github.com/apollomatheus/sentinel.git && cd sentinel
virtualenv ./venv
./venv/bin/pip install -r requirements.txt
```

#### Configure o crontab
Crontab vai executar o Sentinel periódicamente, para isso siga os passos:

1. No terminal, abra o editor do crontab:

$ crontab -e

2. Se for mostrado uma série de opções, aperte ENTER

3. Adicione a seguinte linha:
```
* * * * * cd /home/YOURUSERNAME/sentinel && SENTINEL_DEBUG=1 ./venv/bin/python bin/sentinel.py >> sentinel.log 2>&1
```

* Mude YOURUSERNAME para seu usuário, seja root ou worker01

#### Configuração adicional (opcional)

Se você usa o zcore.conf em uma pasta personalizada (diferente da padrão do ZCore),
altere o sentinel.conf e adicione a linha:

```
terracoin_conf=/path/to/zcore.conf
```


#### Logs e Debug

Para verificar se seu Sentinel está funcionando, execute-o usando: SENTINEL_DEBUG=1
Exemplo:
```
SENTINEL_DEBUG=1 ./venv/bin/python bin/sentinel.py >> sentinel.log
```



