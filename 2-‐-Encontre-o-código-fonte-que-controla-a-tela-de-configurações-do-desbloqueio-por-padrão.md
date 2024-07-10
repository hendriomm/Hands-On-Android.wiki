# Relatório de Desenvolvimento - Tarefa 2

### Especificação
- Encontrar o método que é responsável por escolher qual activity será a próxima de acordo com a opção selecionada.
- Encontrar o método que é responsável efetivamente inicia a próxima activity.
- Encontrar a classe que controla a tela de configurações do desbloqueio padrão (segunda imagem de exemplo)
Relatório.

### Procedimentos

#### 1. Encontrar o método que é responsável por escolher qual activity seria a próxima é necessário ler o código fonte da das 1.2

- **Metodologia:** Similar à Tarefa 1.1, utilizamos o Code Search para procurar a string "Choose a new screen lock", o que nos direcionou ao arquivo `[ChooseLockPattern.java]` correspondente.
- **Resultado:** Encontramos o arquivo no seguinte caminho: `packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java`.
- **Linha relevante:** `<string name="lock_settings_picker_update_lock_title">Choose a new screen lock</string>`.

![Captura de tela 2024-07-10 180346](https://github.com/hendriomm/Hands-On-Android/assets/107960442/2dc9bc61-1b42-48a4-96b4-a36e53f787e4)
Método Pattern acima, que é responsável por escolher qual activity será a próxima de acordo com a opção selecionada.

![Captura de tela 2024-07-10 174914](https://github.com/hendriomm/Hands-On-Android/assets/107960442/7d4af2e9-1b2c-4eff-be35-799241d72c1c)
A classe que controla a tela de configurações do desbloqueio padrão

![Captura de tela 2024-07-10 151828](https://github.com/hendriomm/Hands-On-Android/assets/107960442/97fcc9dc-f00a-4e74-a2c6-f7fb55dc4dd3)

![Captura de tela 2024-07-10 174433](https://github.com/hendriomm/Hands-On-Android/assets/107960442/4a5f784a-3640-4d43-b00a-f72a7f837155)

### Aluno Responsável

**Eduardo Breno de Souza Albuquerque**