# LEVEL UP AI - versão 1.0

Protótipo PWA responsivo em português. Funciona no navegador e pode ser instalado como aplicativo no Android e em navegadores compatíveis no desktop.

## Executar
- Abra `index.html` em um navegador para testar.
- Para instalar como PWA, publique a pasta em um host HTTPS (por exemplo, GitHub Pages) e abra o endereço no Chrome/Edge.
- No Android: menu do navegador > **Instalar app** ou **Adicionar à tela inicial**.

## O que já funciona
- Hábitos diários personalizáveis e check-ins.
- Pontuação diária, XP e níveis.
- Objetivos com marcação de conclusão.
- Feedback reflexivo local (não usa uma API de IA).
- Salvamento local no dispositivo.
- Exportação dos dados em JSON.
- Layout responsivo e suporte básico offline após primeira visita.

## Limite importante
O módulo chamado “AI Critic” nesta primeira versão usa regras locais simples, não um modelo generativo. Para IA real, conecte um backend seguro a um provedor de IA. Não coloque uma chave secreta de API diretamente no HTML/JavaScript público.
