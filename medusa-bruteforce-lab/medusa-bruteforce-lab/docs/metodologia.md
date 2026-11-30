# Metodologia

1. Criar duas máquinas virtuais: Kali Linux e Metasploitable 2.
2. Conectá-las a uma rede Host-only ou interna do VirtualBox.
3. Criar no alvo uma conta descartável chamada `labuser`.
4. Confirmar conectividade e verificar apenas a porta SSH do IP de laboratório.
5. Criar uma wordlist curta com credenciais fictícias.
6. Executar o Medusa com baixa concorrência e limite de encerramento após sucesso.
7. Registrar evidências e analisar o resultado.
8. Remover a conta de teste e desligar o ambiente.

O IP usado nos comandos é ilustrativo e deve ser substituído pelo endereço da VM criada pelo próprio estudante.
