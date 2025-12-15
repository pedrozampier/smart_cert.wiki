# Vídeo explicativo
[Link do vídeo](https://drive.google.com/file/d/1Vw3pHUKb4g9kcEOUWOxW7WGgwbmoY4aa/view?usp=sharing)

# Informações da entrega

- ✨ **Requisições AJAX** para busca de eventos em tempo real
- 🎨 **Interface interativa** com feedback visual via Toast notifications
- 🔍 **Busca instantânea** com debounce para otimização
- 📊 **Renderização dinâmica** de resultados sem reload da página
- 🧪 **Testes de aceitação** para validar funcionalidade AJAX

# Link das PR's

[Implementação de busca AJAX e notificações Toast](https://github.com/pedrozampier/smart_cert/pull/16)

# 🚀 Funcionalidades AJAX Implementadas

## 1. Módulo Ajax Utilities

Utilitário para realizar requisições assíncronas:
- **Método:** `GET`
- **Headers:** Accept JSON + X-Requested-With
- **Tratamento de erros:** Try/catch com feedback visual
- **Credenciais:** Same-origin para manter sessão

```javascript
const response = await Ajax.get([/events/search?q=${searchTerm}](http://_vscodecontentref_/0));