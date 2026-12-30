![Rewardium](assets/banner.png)

<p align="center">
  <a href="README.md" lang="en">English</a> · <strong>Português (Brasil)</strong>
</p>

<p align="center">
  Veja quantos pontos você ganhou hoje no Microsoft Rewards e quanto falta para o próximo resgate.
</p>

<p align="center">
  <a href="https://github.com/Daviihh/Rewardium/releases/download/v4.9.0/Rewardium-Setup.exe"><img src="assets/download-pt-BR.svg" width="272" alt="Baixar o Rewardium para Windows"></a><br>
  Windows 10 e 11 · x64 · 67,3 MiB<br>
  <a href="https://github.com/Daviihh/Rewardium/releases/tag/v4.9.0">Novidades da 4.9.0 e SHA-256</a> · <a href="https://github.com/Daviihh/Rewardium/releases">Todas as versões</a>
</p>

**Novidade da 4.9.0** · Em **Preferências → Agendamento**, escolha quando o Autopilot verifica o progresso e se quer ouvir um aviso ao concluir o dia. [Confira as informações de segurança](https://github.com/Daviihh/Rewardium/releases/tag/v4.9.0) antes de instalar.

![Metas no Rewardium. No exemplo, Nico ganhou 148 pontos hoje e já tem 8.420 dos 10.000 pontos da meta.](assets/goals-pt-BR.png)

## Quanto falta para o próximo resgate?

Neste exemplo, Nico ganhou **148 pontos hoje**. Eles já estão incluídos no saldo de **8.420 pontos**. Para chegar à meta de 10.000, faltam **1.580 pontos**.

- Em **Hoje**, confira o ganho do dia e as atividades pendentes.
- Em **Metas**, dê um nome à recompensa, defina o valor em pontos e acompanhe a raposa na barra de progresso.
- Em **Atividade**, veja quais rotinas terminaram e onde uma execução parou.

## Primeiros passos no Windows

Você precisa do Microsoft Edge e do WebView2. O Python já vem no pacote. Se faltar o Chromium, o instalador faz o download.

1. **Confira o instalador.** O Windows pode mostrar “Editor desconhecido” porque o arquivo não tem assinatura Authenticode. Compare o SHA-256 com o [valor publicado](https://github.com/Daviihh/Rewardium/releases/tag/v4.9.0) antes de abrir.
2. **Abra o `Rewardium-Setup.exe`** e escolha a pasta de instalação.
3. **Experimente o modo Treino** com uma conta fictícia. Em um PC compartilhado, confira qual conta do Edge o Rewardium reconheceu antes de usar o painel real.

> **Antes de usar a automação**
>
> O Rewardium inclui rotinas automáticas. As [regras da Microsoft](https://www.microsoft.com/pt-br/servicesagreement) permitem uma conta Rewards por pessoa e excluem buscas automatizadas das pesquisas válidas. Descumprir essas regras pode colocar sua conta e seus pontos em risco.

<details>
<summary><strong>Como conferir o instalador pelo PowerShell?</strong></summary>

Abra o PowerShell na pasta do download e execute o comando abaixo.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Rewardium-Setup.exe
```

Compare o código completo com o publicado para a mesma versão. Se houver diferença, não execute o instalador.

</details>

<details>
<summary><strong>Como atualizo o Rewardium sem perder meus perfis?</strong></summary>

**Da 4.3.1 em diante** — Aceite o aviso do painel ou acesse **Preferências → Atualizações e backups**. Aguarde o fim das tarefas antes de reiniciar. O Rewardium verifica as atualizações com sua própria chave pública.

**4.3.0 ou anterior da série 4** — Termine as tarefas e escolha **Sair** na bandeja do Windows. Abra o instalador uma vez e selecione a pasta que contém `RewardsCommand.exe`. Confira se o botão diz **Atualizar**. Uma pasta nova cria uma instalação separada.

</details>

<details>
<summary><strong>Como mudar o idioma ou silenciar o cenário?</strong></summary>

Escolha português brasileiro, inglês, espanhol, francês, alemão ou italiano nas boas-vindas ou em **Preferências → Geral**. O instalador e o menu da bandeja seguem o idioma do Windows. Alguns avisos técnicos continuam em português.

Clique no alto-falante ao lado da busca para silenciar o cenário ou recuperar o volume anterior. Os avisos e os sons da mascote mantêm seus próprios volumes.

</details>

## Encontrou um problema?

[Relate o problema no GitHub](https://github.com/Daviihh/Rewardium/issues) com as versões do Rewardium e do Windows e os passos para reproduzir o erro. Oculte dados pessoais nas capturas. Nunca envie arquivos de conta, perfis do navegador, cookies ou registros de atividade.

O Rewardium é um projeto independente de código fechado, sem vínculo ou endosso da Microsoft.
