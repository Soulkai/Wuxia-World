# Reino do Dao Bot — Versão Next

Build mais completa do MVP do bot Wuxia/Xianxia para WhatsApp.

## Novidades desta versão
- `/changelog`
- múltiplos prefixos: `/ . ! #`
- aliases de comandos
- menu completo com emojis
- moedas expandidas
- fome, sede e sono
- taberna e dormir
- exploração com animais selvagens, bandidos, NPCs, quests e itens
- viagem entre regiões
- merchant NPC e venda para NPC
- seita/clã com `/lojacla`
- técnicas de combate equipáveis
- combate PvE em turnos simplificados
- aparência por URL em `/mudaraparencia`
- suporte a anexar imagem por URL em perfil, encontros e eventos PvE quando houver URL cadastrada

## Como rodar no Windows
No cmd:
```bat
copy .env.example .env
npm install
npm start
```

No PowerShell:
```powershell
Copy-Item .env.example .env
npm install
npm start
```

## Observação
Este projeto usa `whatsapp-web.js`, uma solução não oficial baseada no WhatsApp Web.
