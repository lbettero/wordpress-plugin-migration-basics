---
name: wordpress-plugin-migration-basics
description: Planeja e verifica atualizações de plugins WordPress que afetam contratos de API, requisitos de execução ou dados persistentes.
metadata:
  version: "1.0.0"
---

# Fundamentos de migração de plugins WordPress

1. Identifique as versões de origem suportadas, os requisitos de destino e os contratos públicos a preservar. Leia os metadados do plugin e localize o código executado quando uma instalação ativa é atualizada.
2. Rastreie os dados do plugin. Defina o estado esperado após a atualização e os passos de recuperação antes de alterar dados persistentes.
3. Aplique as migrações pelo fluxo de atualização do plugin ativo. Permita repetir cada etapa com segurança e registre sua conclusão após conferir o efeito. Preserve o escopo do site ou da rede.
4. Compare uma instalação limpa com cada caminho distinto de atualização suportado, usando dados fictícios. Verifique contratos, reexecução e recuperação de interrupções quando aplicável.
5. Registre os caminhos testados, as lacunas de cobertura e as instruções de recuperação. Explique separadamente como reverter o código e restaurar os dados.

## Exemplo

Ao renomear uma chave de configuração, preencha a chave antiga, atualize o plugin ativo e verifique a mesma configuração pela interface. Rode a migração de novo e confirme que um valor mais recente é preservado.

## Autoria e fontes

- Autoria e adaptação: Lívia Bettero (Voxiferum), conforme o [README](README.md). A edição básica deriva da skill WordPress Plugin Migration, da HumanitasTech, identificada no mesmo arquivo.
- O [padrão editorial](https://github.com/lbettero/padronizar-skills/tree/v1.0.1) orientou esta revisão, preparada com o Codex.
