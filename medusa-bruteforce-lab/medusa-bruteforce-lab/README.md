# Laboratório: Simulação de Brute Force com Medusa

> **Uso exclusivamente educacional.** Execute os testes somente em máquinas virtuais próprias, isoladas e com autorização explícita. Não utilize os comandos contra endereços públicos, redes de terceiros ou contas reais.

## Objetivo

Demonstrar, em um laboratório controlado, como uma tentativa limitada de descoberta de senha pode ser realizada com o Medusa e por que senhas fracas e ausência de controles de acesso representam riscos.

## Ambiente

- Kali Linux: máquina de auditoria.
- Metasploitable 2: alvo intencionalmente vulnerável, em VM local.
- VirtualBox: hipervisor.
- Medusa: ferramenta de auditoria de autenticação.
- SSH: serviço de teste.

**Rede recomendada:** adaptador *Host-only* ou rede interna do VirtualBox. Não exponha o alvo à internet nem à rede corporativa/doméstica.

## 1. Preparar o alvo

Na VM Metasploitable 2, entre com uma conta administrativa do próprio laboratório e crie uma conta descartável:

```bash
sudo adduser labuser
```

Defina a senha de laboratório `Lab@2026` quando o sistema solicitar. Não reutilize essa senha em nenhum serviço real.

Descubra o IP da VM alvo:

```bash
ip addr
```

Anote o endereço da interface conectada à rede Host-only. Nos exemplos abaixo, substitua `192.168.56.102` pelo IP real do seu laboratório.

## 2. Verificar conectividade e serviço

No Kali, teste a conectividade:

```bash
ping -c 3 192.168.56.102
```

Verifique somente a porta SSH do alvo autorizado:

```bash
nmap -sV -p 22 192.168.56.102
```

Confirme que a porta 22 está aberta antes de prosseguir. Se o serviço não estiver disponível, não tente outros hosts: corrija a configuração da VM.

## 3. Preparar uma pequena wordlist

No Kali, dentro da pasta do projeto:

```bash
cat > wordlists/senhas-teste.txt <<'EOF'
SenhaIncorreta1!
Teste123!
Lab@2026
EOF
```

A lista é pequena e criada exclusivamente para esta demonstração. A terceira entrada corresponde à senha configurada para a conta descartável `labuser`.

## 4. Executar a simulação com Medusa

Confirme que o Medusa está instalado:

```bash
medusa -h
```

Execute uma verificação limitada contra **a VM de laboratório**:

```bash
medusa -h 192.168.56.102 -u labuser -P wordlists/senhas-teste.txt -M ssh -t 2 -f -O relatorio/medusa.log
```

Parâmetros:

- `-h`: endereço do host de laboratório.
- `-u`: usuário de teste.
- `-P`: arquivo com as senhas de teste.
- `-M ssh`: módulo SSH.
- `-t 2`: limita a execução a duas tarefas paralelas.
- `-f`: encerra após encontrar uma credencial válida.
- `-O`: grava a saída em arquivo.

O resultado depende da configuração do SSH, da conta e da versão do Medusa. Não considere uma mensagem isolada como prova de acesso: valide o resultado com cuidado e registre apenas o necessário.

## 5. Registrar evidências

Salve capturas de tela sem mostrar senhas reais ou dados pessoais:

1. Configuração da rede isolada das VMs.
2. IP do alvo e resultado da verificação da porta 22.
3. Wordlist de laboratório (sem credenciais reais).
4. Execução do Medusa e resultado.
5. Medidas de proteção aplicadas.

Coloque as imagens na pasta `screenshots/` e descreva cada uma no relatório.

## 6. Mitigações recomendadas

- Preferir autenticação por chave SSH.
- Desabilitar login SSH direto de root.
- Aplicar política de senhas fortes e exclusivas.
- Usar MFA quando disponível.
- Limitar tentativas de autenticação e aplicar bloqueio temporário proporcional.
- Monitorar logs de autenticação e alertar sobre tentativas repetidas.
- Restringir o acesso SSH por firewall e VPN.
- Manter sistemas e serviços atualizados.

## 7. Encerramento

Remova a conta de teste quando terminar:

```bash
sudo deluser --remove-home labuser
```

Desligue as VMs e mantenha o ambiente de laboratório isolado.

## Estrutura

```text
medusa-bruteforce-lab/
├── README.md
├── docs/
│   ├── introducao.md
│   ├── metodologia.md
│   └── conclusao.md
├── wordlists/
│   └── senhas-teste.txt
├── screenshots/
└── relatorio/
    ├── medusa.log
    └── relatorio-final.md
```
