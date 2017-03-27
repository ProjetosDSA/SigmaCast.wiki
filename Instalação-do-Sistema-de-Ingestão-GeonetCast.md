![](http://pituna.cptec.inpe.br/sigmacast/img/projeto/banner-projeto.jpg)

***
_**SigmaCast-**_ A short run monitoring and forecasting system based on remote sensing products

_**GeonetCast-**_ Low cost system for receiving and analyzing environmental data

***
 _**Abstract:**_
 >  Instalação do Programa CMCS para configuração do receptor**_

> Para o acesso as configurações do receptor Novra S300D, o programa CMCS deverá ser instalado. Para instalação copie e descompacte o arquivo “CMCS300-2.1.10.tar.gz” fornecido junto ao pacote de instalações descompactando em /dados/web/Downloads. Veja o exemplo nas figuras abaixo: 

 FIGURA-DESCOMPACTAÇÃO DO ARQUIVO DE CONFIGURAÇÃO DO RECEPTOR

   Como administrador instale o programa:

 FIGURA-INSTALAÇÃO DO ARQUIVO DE CONFIGURAÇÃO DO RECEPTOR

 - Configuração de rede para o receptor Novra S300D
> Para o funcionamento do receptor Novra S300D será necessário uma interface de rede configurada para recepção do sinal na mesma faixa de IP do receptor. A configuração do fabricante para o receptor é 192.168.0.11. Iremos configurar a interface eth1 para receber os dados do receptor. No canto superior direito, clique com o botão direito do mouse no ícone de  redes e escolha “Edit Connection” como na figura a seguir:


FIGURA- CONFIGURAÇÃO DO RECEPTOR COM A INTERFACE ETH1


Escolha a interface “eth1” e clique em “Edit”
Coloque um IP da mesma rede 192.168.0.xxx, menos o 11 que é o IP do receptor. Veja uma configuração exemplo abaixo. 
O gateway poderá ser qualquer IP do mesmo range até mesmo o da mesma interface. 

FIGURA- DEFININDO O GATEWAY PARA A INTERFACE ETH1


 - Configuração do Receptor Novra - S300D

Conecte o receptor na placa já configurada, conecte o cabo da antena e ligue-o na tomada, a luz vermelha, “Power” e a azul “Lock” do meio deverão ascender.  Entre no programa CMCS, uma vez já na interface CMCS o entre no receptor através do IP do mesmo, veja na figura abaixo:


FIGURA- ENTRAR NO PROGRAMA CMCS COM IP


Coloque a senha padrão “Novra_S2”. Para visualizar o resultado, utilizamos o comando “show satélite” que mostra as configurações da interface para a recepção do satélite. Veja na figura abaixo:

FIGURA-VERIFICANDO AS CONFIGURAÇÕES DA INTERFACE PARA RECEPÇÃO DO SATÉLITE

É possível mudar qualquer parâmetro acima, para isso siga instruções do manual do Novra S300D “CMCS300User Manual_V1.0.4.pdf” disponibilizados junto aos pacotes de instalações.


 -  Instalação Física

Para instalação física é necessário o equipamento receptor, compatível com o padrão ETHERNET, e um sistema operacional CentOS 6 – X86_64, compatível com as configurações do hardware escolhido.

 - Sistema Operacional 

Para instalação do sistema operacional, recomendamos algumas configurações necessárias para o funcionamento do SigmaCAST. Mostrado na figura abaixo.

 - Estrutura de Disco 

FIGURA -ESTRUTURA DE DISCO

 - Softwares necessários

•	Postgre SQL;
•	Java;
•	Tomcat;
•	Apache;
•	Fazzt Kencast;
•	Gdal(NetCDF,HDF,GRIB,GEOTIFF)

 - Softwares adicionais

•	Filezilla;
•	Firefox;
•	System-Config-LVM;

 - Instalação Utilizando o Módulo Desktop 

   Para a instalação utilizando o módulo desktop é necessário realizar os procedimentos:

•	Instalar o sistema operacional e atualização, com a opção desktop;
•	Desabilitar iptables;
•	Alterar o arquivo config, salvar e reiniciar, conforme a figura abaixo:


FIGURA-PROCEDIMENTOS DE INSTALÇÃO MÓDULO DESKTOP

Obs: Para edição dos arquivos de configuração, poderá usar os editores Gedit, Nano e VI.

   Edite o arquivo “sysctl.conf” localizado em /etc e adicione ao final do arquivo as seguintes linhas, salve e saia do editor, conforme a figura abaixo:


FIGURA-EDITANDO O ARQUIVO SYSCTL.CONF

 - Para placas ETHERNET

   Instale o repositório ELREPO, importando a chave pública, conforme a figura abaixo:


FIGURA -REPOSITORIO ELREPO


   As Informações detalhadas do GPG key usado pelo ELRepo Project,  serão encontradas em: https://www.elrepo.org/tiki/key (external link). Se o sistema Secure Boot estiver habilitado, para mais informações, acessar a página SecureBootKey.

   Instalação ELRepo para RHEL-7, SL-7 ou CentOS-7,conforme  figura abaixo.


FIGURA -INSTALAÇÃO CENTOS-7

   Para instalar ELRepo para RHEL-6, SL-6 ou CentOS-6,conforme figura abaixo:


FIGURA-INSTALAÇÃO CENTOS-6

   Para instalar ELRepo para RHEL-5, SL-5 ou CentOS-5,conforme figura abaixo:


FIGURA-INSTALAÇÃO CENTOS-5

   Outros repositórios:

EPEL - RHEL/CentOS 7 64 Bit, conforme figura abaixo:


FIGURA-EPEL-RHEL/CENTOS 7 64 BIT

RHEL/CentOS 6 64-Bit, conforme Figura abaixo:


FIGURA-RHEL/CENTOS6 64-BIT

RHEL/CentOS 5 64-Bit, conforme figura abaixo


FIGURA-RHEL/CENTOS5 64-BIT

   Após este procedimento é necessário salvar o arquivo, instalar os aplicativos do dvb utils, e  executar o comando conforme figura abaixo:


FIGURA-INSTALAÇÃO DOS APLICATIVOS DVB UTILS

   Instale outro mirror, conforme figura abaixo:

FIGURA-INSTALAÇÃO MIRROR

Links Relacionados, conforme figura abaixo: [http://www.alblas.demon.nl/wsat/software/eumetcast_linux.html](http://www.alblas.demon.nl/wsat/software/eumetcast_linux.html)
[http://linuxtv.org/wiki/index.php/W_scan](http://linuxtv.org/wiki/index.php/W_scan)


FIGURA LINKS RELACIONADOS

***