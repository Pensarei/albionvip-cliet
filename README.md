# 👑 Albion VIP — Cliente Desktop e Android

O [Albion VIP](https://albionvip.com/) coleta dados de mercado do Albion Online e mostra o estado da captura em tempo real. Você pode contribuir com o projeto comunitário Albion Online Data ou, com uma assinatura VIP, enviar suas ordens de mercado para uma base privada.

O Windows é a plataforma principal. O Android está em beta, e as versões para macOS e Linux continuam em aprimoramento.

## Atualizações na v2.0.4

O Albion VIP verifica a versão ao iniciar e a cada 6 horas enquanto está em execução. Se a conexão falhar, o app tenta novamente. A captura só é bloqueada quando o aplicativo confirma uma versão mais nova.

Se fechar o aviso, use **Atualizar para v…** na barra superior do Desktop ou **Baixar atualização** na tela inicial do Android para reabrir os downloads.

[Ver as correções da v2.0.4](https://github.com/Pensarei/albionvip-cliet/releases/tag/v2.0.4)

## Download e instalação

[Baixe a versão mais recente](https://github.com/Pensarei/albionvip-cliet/releases/latest) e escolha o arquivo do seu sistema. Se houver uma opção com o sufixo `-Beta`, use-a apenas se a versão principal apresentar problemas.

### 🪟 Windows

1. Baixe `AlbionVIP-Windows-2.0.4.exe` e execute o instalador. Se o cliente estiver na bandeja, autorize o encerramento para substituir o executável.
2. Se faltar o driver de captura, o assistente do **Npcap** abrirá automaticamente. Mantenha as opções padrão e conclua a instalação.
3. Na tela final, marque **Abrir Albion VIP** se quiser iniciar o aplicativo imediatamente.

Se você cancelar a instalação do driver, poderá retomá-la pelo botão **Instalar Npcap** no aplicativo.

### 🤖 Android — Beta

1. Baixe e abra `AlbionVIP-Android.apk`. Se solicitado, autorize a instalação pelo aplicativo usado para baixar o arquivo.
2. Permita as notificações para receber avisos de servidor e localização.
3. Ao iniciar a captura, autorize a VPN local e mantenha o Albion VIP em execução enquanto joga.

A VPN é restrita ao Albion Online. O Android exibe o ícone de VPN enquanto a captura está ativa.

Se você usa uma versão oficial com a mesma assinatura, instale o APK por cima da versão atual. Quem ainda usa a beta anterior à assinatura oficial precisa desinstalá-la uma única vez.

### 🍎 macOS

1. Remova a versão anterior e extraia `AlbionVIP-Mac.zip` pelo Finder.
2. Abra a pasta `AlbionVIP-Mac` e execute `run.command`. O script remove a quarentena do aplicativo e solicita a senha do macOS para iniciar a captura.
3. Se o macOS bloquear a execução, confira a origem do arquivo antes de autorizar a abertura em **Ajustes do Sistema → Privacidade e Segurança**.

[Assistir ao tutorial de instalação no macOS](https://drive.google.com/drive/folders/1CDMcsKtiZpM0GAZb1LyRpnAeOC-75Msh?usp=sharing)

### 🐧 Linux

Extraia `AlbionVIP-Linux-App.zip` e abra o terminal na pasta do executável. No Ubuntu ou Debian, execute:

```bash
sudo apt update
sudo apt install libpcap-dev libcap2-bin -y
chmod +x AlbionVIP
sudo setcap cap_net_raw,cap_net_admin=eip ./AlbionVIP
./AlbionVIP
```

## Se a captura não iniciar

- **Servidor não identificado** — viaje para outra cidade até o aplicativo reconhecer o servidor. O envio de dados fica pausado durante esse período.
- **Localização não identificada** — saia do mercado ou mude de mapa para o aplicativo reconhecer sua localização.
- **Sem tráfego com NoPing ou ExitLag** — altere o roteamento para **NDIS (Legado)** ou **WFP** e reinicie a captura.

## Privacidade

Com o modo privado desativado, os dados compatíveis vão para o Albion Online Data. Com o modo privado ativo, as ordens de mercado do assinante vão para a base privada. O envio de especializações tem controle próprio e exige VIP confirmado.
