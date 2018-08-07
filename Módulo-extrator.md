#### Requisitos

* Portabilidade em diferentes distribuições Linux sem pressupor instalação de programas excepcionais
* Ser capaz de funcionar apartir do pendrive
* Obter as especificações, as informações de uso e os dados de saúde do hardware mais importantes do computador em questão
* Armazenar dados extras para consulta eventual
* Armazenar informações que facilitem uma posterior organização dor registros: horário, nome do computdor e nome do laborátorio 
* Possuir uma saída legível idependentemente do módulo central, em prol da flexibilidade de utilização

Para coseguir isto, faremos o programa em Python e quando for preciso lidar com arquivos XML, usaremos a biblioteca xmltodict para converter XML em dicionário (também conhecido como mapa) e dicionário em XML.

#### Funcionamento em etapas

1. Verificar se está rodando com permissões de root e, caso contrário, abortar.
2. Obter informações a partir do usuário
	* Nome que identifique o computador de forma única (código do PC)
	* Selecionar pasta do laboratório em quastão
	* Confirmação do horário
3. Criar pasta para as informações do computador, nomeada com o seu código.
4. Armazenar as saídas dos comandos a seguir em arquivos
	* lshw -xml (nome: lshw.xml)
	* dmesg (nome: dmesg.txt)
5. Obter as informações a seguir e armazenar em um arquivo XML (nome: <codigo_pc>.xml)
	* Versão do Labinfo
	* Data com precisão de segundos em formato para ordenação (aaaammddhhss)
	* Placa-mãe
		* Modelo
		* Número de slots de memória
		* Número de portas SATA
		* Número de slots PCI
		* Número de slots PCIe
	* CPU
		* Modelo
		* Arquitetura (32 bit, 64 bits)
		* Frequência (MHz)
	* Memória RAM
		* Tamanho (MB)
		* Tecnologia (DDR, DDR2, DDR3, etc)
		* Frequência de operação (MHz)
		* Modo do canal (single chanel, dual chanel, quad chanel, flex)
		* Para cada pente:
			* Tamanho (MB)
			* Frequência máxima (MHz)
			* Slot
	* Dísco Rígido (para cada HD)
		* Modelo
		* Tamanho (GB)
		* Porta (SATA, PATA/IDE)
		* Velocidade nominal de transferência de dados (MB/s)
		* Velocidade medida de leitura e escrita (?) (SATA, PATA/IDE)
		* Status SMART e resultados de testes (a definir)
			* Podemos usar o smartctl que obtém os parâmetros e também realiza testes
	* Driver de CD/DVD (para cada driver)
		* Modelo
		* Capacidades (leitura/escrita CD, leitura/escrita DVD)
		* Porta (SATA, PATA/IDE)

