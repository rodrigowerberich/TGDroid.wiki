# Painel de distribuição de energia
O painel de controle central é a placa que gerencia e distribui a energia do robô. Ele possui um switch de energia para cada componente, podendo assim ligá-los de maneira independente, além de um switch geral que desliga toda a energia do sistema.

Ela também possui uma série de dispositivos para tentar estabilizar a distribuição e impedir que ocorra maiores problemas. Segue uma imagem do lado esquerdo do esquemático da placa.![Esquemático](https://github.com/rodrigowerberich/TGDroid/blob/master/Circuitos/Novo%20Painel/NovoPainel_Esquem%C3%A1tico_1.png)

O sistema utiliza 2 baterias para poder durar mais tempo. Ele é alimentado com uma tensão de 7.4v (Baterias Lipo de 2 células), o que também possibilita a troca de baterias sem necessitar desligar o sistema. Os diodos D1 e D2 são diodos de potência que impedem que existam picos de correntes entre as duas baterias, nesse caso, os diodos devem ser capazes de aguentar pelo menos 10A cada. 

Em seguida temos um capacitor grande C6 (2200uF) que serve para estabilizar as flutuações de tensão que podem ocorrer na bateria.

J8 é a chave geral do circuito, ela está em paralelo com um snubber (capacitor de 100nF em série com um resistor de 100 Ohms). Isso aumenta a vida útil da chave e diminui o impacto do corte de energia no sistema.

J3 é o voltímetro geral, para poder saber qual a tensão que o sistema está recebendo.