# Aura Effects T20

**Se está perto, está sob o efeito. Se saiu do alcance, o efeito desaparece.**

Algumas habilidades não afetam apenas quem as utiliza. Elas irradiam poder, protegem aliados próximos ou prejudicam inimigos que ousam se aproximar.

O **Aura Effects T20** automatiza esse tipo de habilidade no Foundry VTT!

Com ele, você pode transformar Efeitos Ativos em auras que acompanham seus personagens e aplicam seus efeitos automaticamente aos tokens dentro do alcance configurado.

Auras de proteção, presença aterradora, campos mágicos e habilidades de influência sobre criaturas próximas: configure o efeito uma vez e deixe o módulo cuidar de quem está dentro da área.

Esta versão é adaptada para o sistema **Tormenta20**, com compatibilidade com Foundry VTT 14 e tradução para português brasileiro.

---

## ✨ O que o módulo oferece?

- **Auras automáticas:** efeitos são aplicados aos tokens que entram no alcance e removidos quando saem.
- **Visualização na cena:** regiões representam a área de influência da aura.
- **Alcance configurável:** determine a distância de atuação de cada aura.
- **Seleção de alvos:** escolha se a aura afeta aliados, inimigos ou outras disposições.
- **Aplicação no próprio personagem:** decida se o criador da aura também recebe seu efeito.
- **Controle de acúmulo:** impeça que bônus de auras iguais se acumulem indevidamente.
- **Melhor efeito prevalece:** configure qual aura deve vencer quando existem efeitos não acumuláveis com o mesmo nome.
- **Auras condicionais:** utilize scripts para determinar quando uma aura deve afetar determinado token.
- **Auras restritas a combate:** limite a atuação de uma aura aos momentos em que seu personagem participa de um combate.
- **Integração com Tormenta20:** reconhece a estrutura de efeitos do sistema e acompanha mudanças no equipamento que podem suprimir ou reativar uma aura.

---

## 🪄 Como funciona?

O Aura Effects utiliza os Efeitos Ativos do Foundry como base.

Você não precisa criar uma habilidade completamente nova: basta configurar um efeito existente como uma aura.

### 1. Crie ou abra um Efeito Ativo

Abra a ficha do personagem e acesse a configuração de um Efeito Ativo.

Na aba **Detalhes**, utilize a opção para converter o efeito em uma aura.

A janela de configuração passa a apresentar uma aba adicional chamada **Aura**.

### 2. Configure a aura

Nessa aba, você define as características da área de influência:

- Distância de atuação.
- Se o próprio personagem recebe o efeito.
- Quais disposições podem ser afetadas.
- Se o efeito pode acumular com outras auras.
- Qual efeito deve prevalecer quando não há acúmulo.
- Se a aura funciona somente durante combates.
- Se deve ser desativada quando o token estiver oculto.
- Como a aura será visualizada na cena.

### 3. Configure os efeitos

Na aba **Efeitos**, configure normalmente as alterações que serão aplicadas aos personagens afetados.

O módulo utiliza essas alterações para criar os efeitos correspondentes nos tokens que estiverem dentro da área.

### 4. Utilize a habilidade normalmente

Quando a aura estiver ativa, o módulo acompanha a posição dos tokens.

- Ao entrar na área, o token recebe o efeito.
- Enquanto permanecer no alcance, o efeito continua aplicado.
- Ao sair da área, o efeito é removido.
- Se a aura deixar de estar ativa, os efeitos correspondentes também são atualizados.

Tudo acontece automaticamente, sem precisar aplicar ou remover manualmente os efeitos de cada personagem.

---

## 🎯 Controle de alcance e alvos

Cada aura possui suas próprias regras de atuação.

### Alcance

Defina a distância máxima entre o personagem que emite a aura e os tokens afetados.

O cálculo considera as configurações de distância e diagonal da grade do Foundry.

### Disposição

Escolha quais tokens podem receber o efeito:

- Aliados.
- Inimigos.
- Outras disposições disponíveis na configuração.

Isso permite criar habilidades que beneficiam companheiros, ameaçam adversários ou afetam grupos específicos.

### Aplicar ao próprio personagem

Uma aura pode afetar somente os outros personagens ou também beneficiar quem a emite.

Por exemplo, uma habilidade de proteção pode conceder seu bônus ao próprio personagem e aos aliados próximos.

### Somente em combate

Uma aura pode ser configurada para funcionar apenas quando o personagem que a emite participa de um combate.

Ao entrar ou sair do combate, o módulo atualiza automaticamente a aplicação do efeito.

### Desativar quando oculto

Também é possível configurar uma aura para deixar de atuar enquanto o token emissor estiver oculto.

---

## ⚖️ Controle de acúmulo

Quando dois personagens emitem a mesma aura, nem sempre faz sentido que os bônus sejam somados.

O Aura Effects oferece ferramentas para controlar esse comportamento.

### Não acumular

Você pode impedir que duas auras com o mesmo nome acumulem seus efeitos sobre um personagem.

### Melhor efeito prevalece

Além de impedir o acúmulo, é possível configurar uma fórmula para determinar qual aura deve prevalecer.

Por exemplo:

Dois personagens emitem uma aura que concede bônus de Defesa. Um concede +2 e outro +4.

Em vez de receber +6, o personagem afetado recebe somente o melhor bônus: +4.

A fórmula permite definir como essa comparação será realizada.

### Avaliação antecipada

A opção de avaliar as alterações antes da aplicação permite calcular os valores com base no personagem que emite a aura, em vez de utilizar os atributos de cada personagem afetado.

Isso é útil para habilidades cujo bônus depende de um atributo do emissor.

---

## 🎨 Visualização das auras

As auras podem ser representadas diretamente na cena por regiões vinculadas ao token emissor.

A área visual acompanha o personagem e representa o espaço de atuação mecânica da habilidade.

Na versão para Foundry VTT 14, a visualização utiliza o sistema de Regions do próprio Foundry.

Isso significa que a região representa a área de influência da aura, e não apenas um círculo decorativo.

A configuração de colisão determina como paredes interferem na área.

**Observação:** a versão atual utiliza regiões do tipo emanação. Efeitos entre diferentes níveis de elevação ainda não são considerados.

---

## 🧩 Scripts condicionais

Para situações mais específicas, o Aura Effects permite utilizar scripts condicionais.

Eles permitem avaliar condições antes de aplicar uma aura a determinado token.

Isso abre possibilidades para regras personalizadas, como:

- Afetar somente personagens que atendam a determinados critérios.
- Verificar informações do emissor e do alvo.
- Aplicar regras especiais de alcance ou elegibilidade.
- Adaptar o comportamento da aura às necessidades da campanha.

Esse recurso exige conhecimento de JavaScript e das estruturas de dados do Foundry e do sistema utilizado.

---

## ⚔️ Integração com Tormenta20

Esta versão adapta o Aura Effects à estrutura de Efeitos Ativos do Tormenta20.

Uma particularidade importante é o funcionamento dos efeitos vinculados a equipamentos.

No Tormenta20, a condição de equipamento é controlada pelo próprio item, por meio do campo `system.equipado`.

Por isso, esta versão inclui uma atualização específica para acompanhar alterações nos itens.

Quando um equipamento que concede uma aura é equipado ou desequipado, o módulo atualiza a região e a aplicação dos efeitos correspondentes.

Isso evita que uma aura continue ativa indevidamente após o personagem deixar de utilizar o equipamento que a concede.

---

## 📦 Instalação

### Pelo Foundry VTT

1. Abra o Foundry VTT.
2. Acesse **Configurar e Instalar → Módulos de Complemento → Instalar Módulo**.
3. Cole o endereço abaixo no campo **URL do Manifesto**:

   `https://github.com/keitan-lend/aura-effects-t20/releases/latest/download/module.json`

4. Clique em **Instalar**.
5. Entre no mundo de Tormenta20.
6. Acesse **Configurar Partida → Gerenciar Módulos**.
7. Ative o **Aura Effects**.

### Instalação manual

1. Acesse a página de [Releases](https://github.com/keitan-lend/aura-effects-t20/releases).
2. Baixe o arquivo `module.zip` da versão desejada.
3. Extraia o conteúdo na pasta `Data/modules/auraeffects`.
4. Confirme que o arquivo `module.json` está diretamente dentro dessa pasta.
5. Reinicie o Foundry VTT.
6. Ative o módulo nas configurações do mundo.

---

## ℹ️ Compatibilidade e observações

- **Foundry VTT:** versão 14.
- **Versão verificada:** 14.367.
- **Sistema principal:** Tormenta20.
- **Dependências obrigatórias:** nenhuma declarada no manifesto.
- **Idioma:** Português (Brasil), além de outros idiomas herdados do projeto original.

O módulo utiliza o sistema de Regions do Foundry VTT 14 para representar as auras. Algumas opções existentes em versões anteriores do Aura Effects foram removidas ou alteradas nessa adaptação para a nova arquitetura.

---

## 🧩 Sobre o projeto

Este projeto é uma adaptação do **Aura Effects**, desenvolvido originalmente por [Michael Roth](https://github.com/roth-michael).

O fork mantém a funcionalidade central do projeto original e adiciona ajustes específicos para o Tormenta20.

### Alterações desta versão

- Compatibilidade com Tormenta20 e Foundry VTT 14.
- Correção da seleção de efeitos não acumuláveis.
- Atualização das auras quando itens são equipados ou desequipados.
- Tradução para português brasileiro completada.
- Ajustes de compatibilidade com a estrutura de Efeitos Ativos do sistema.

**Desenvolvimento e manutenção:** [keitan-lend](https://github.com/keitan-lend)

**Repositório:** https://github.com/keitan-lend/aura-effects-t20

**Projeto original:** https://git.gay/roth-michael/Aura-Effects

---

**Que sua presença fortaleça seus aliados e faça seus inimigos pensarem duas vezes antes de se aproximar!**