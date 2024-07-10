A tela que define o padrão de desbloqueio tem múltiplas variações dependendo da entrada do usuário, são 7 no total.

O Enum foi encontrado pesquisando por "enum" no arquivo packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java

![image](https://github.com/hendriomm/Hands-On-Android/assets/71401015/b2336929-0b35-4f51-8d9d-d4958bbf0009)

A função responsável por fazer a troca entre os estados é updateStage e foi encontrada pesquisando no arquivo por "Introduction", um dos estados listados no Enum Stage.

![image](https://github.com/hendriomm/Hands-On-Android/assets/71401015/87ef3b2c-95d1-4156-8dba-4aacf754c0ad)

Depois, foi feita uma busca no arquivo pelo nome da função para encontrar as transições entre os estados.

![image](https://github.com/hendriomm/Hands-On-Android/assets/71401015/0d93f4d7-a565-4f9b-a9e0-ac591f9d996d)

Responsável: Raquel Folz Cavalcante