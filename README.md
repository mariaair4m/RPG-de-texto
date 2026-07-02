# RPG de texto em Java - Botanic Rebot
<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Paradigma-POO-blue?style=for-the-badge" alt="POO"/>
  <img src="https://img.shields.io/badge/Ambiente-Eclipse-purple?style=for-the-badge&logo=eclipse" alt="Eclipse"/>
</p>

---

## 📝 Sobre o Projeto

O **Botanic Reboot** é um jogo de RPG baseado em interações textuais desenvolvido em **Java** como parte da **Atividade Prática Supervisionada (APS)** para a disciplina de *Linguagem de Programação Orientada a Objetos (LPOO)* na **Universidade Paulista (UNIP)** (2025).

O jogo aborda de forma lúdica a temática de **educação ambiental no contexto das metrópoles**, contextualizando os perigos da exploração desenfreada dos recursos naturais do nosso planeta.

### Enredo
  O jogo se passa no ano de **2156**, em um cenário pós-devastação totalmente urbano e sem criaturas vivas. O jogador controla um robô de limpeza reprogramado (antigo projeto R.E.P.O.) na cidade de *NeoVila*. Ao encontrar um misterioso dispositivo hexagonal contendo um holograma gravado em 2025 pelo cientista Rodrigo Santos, o robô descobre a existência do último **projeto de germinação ativa** (Projeto GENESIS). A partir daí, o personagem precisa tomar decisões cruciais que mudarão o rumo da história e o destino ecológico da Terra.

## ⚙️ Funcionalidades e Regras do Jogo

*   **Sistema de Escolhas e Alinhamento:** As decisões do jogador somam pontos em três eixos principais: **Inteligência**, **Destreza** e **Criatividade**. 
*   **Combate em Turnos:** Enfrente robôs inimigos (como o *S3NTIN3L4-CH4*) usando ações como *Golpe Relâmpago* (ataque) ou *Usar Bateria* (recuperação de HP).
*   **Múltiplos Finais:** O desfecho da narrativa depende do seu atributo predominante:
    *   **Inteligência:** Reprograma os outros robôs para restaurar a superfície terrestre juntos.
    *   **Destreza:** Assume a missão de germinação sozinho, enfrentando o mundo com seus próprios recursos.
    *   **Criatividade:** Entra em conflito interno (culpa/ódio), transforma-se em um vingador robusto e foca em aniquilar todos os robôs destrutivos.
*   **Tratamento de Exceções:** Sistema robusto com blocos `try-catch` para evitar falhas ou entradas inválidas do usuário no console.

## 📐 Estrutura do Código e Pilares de POO

O projeto foi inteiramente estruturado aplicando os conceitos clássicos da Programação Orientada a Objetos:

*   **Encapsulamento:** Atributos protegidos por modificadores de acesso (`protected` e `private`) e acessados com segurança via métodos `getters` e `setters`.
*   **Herança:** A classe abstrata `Personagem` serve de base (`extends`) para as classes `Jogador` e `Inimigos`.
*   **Abstração e Interfaces:** Criação da interface `iAtaque` que dita as regras para as mecânicas de combate das entidades.
*   **Polimorfismo:** Sobrescrita de métodos (`@Override`) para personalizar o comportamento de ataque de cada classe derivada e sobrecarga de métodos na classe `Historia` para tratar erros.

### Arquitetura de Classes:
*   `Principal.java`: Contém o método `main` que inicia o fluxo.
*   `Personagem.java`: Classe abstrata mãe.
*   `Jogador.java` & `Inimigos.java`: Classes filhas com regras específicas de atributos e buffs.
*   `iAtaque.java`: Interface que assina a mecânica de combate.
*   `Historia.java`: Responsável por armazenar e imprimir o enredo do jogo divididos em atos.
*   `LogicaDoJogo.java`: Controla o fluxo lógico, inputs, combates e validações do sistema.
