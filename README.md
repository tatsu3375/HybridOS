# HybridOS Package Repository

Repositório oficial de pacotes do **HybridOS 1.0**, gerenciado pelo HPM (HybridOS Package Manager).

## Conteúdo

- `hpm`: cliente do gerenciador de pacotes.
- `index.json`: catálogo de pacotes e metadados.
- `index.json.sig`: assinatura Ed25519 do catálogo.
- `public.pem`: chave pública usada para verificar a assinatura.
- `packages/`: pacotes distribuídos diretamente pelo repositório.

## Requisitos

- Python 3
- OpenSSL
- Conexão HTTPS

## Uso

- `hpm`
- `hpm search git`
- `hpm install git`
- `hpm list`
- `hpm remove git`

## Integridade e segurança

O catálogo `index.json` é assinado com Ed25519. O cliente verifica a assinatura usando a chave pública incorporada ao HPM.

Os pacotes também são verificados por SHA-256 antes da instalação.

Pacotes podem ser hospedados na pasta `packages/` ou em URLs HTTPS externas declaradas no catálogo.

**Nunca publique a chave privada de assinatura.** Ela deve permanecer protegida pelo mantenedor do repositório.

## Desenvolvimento

Para adicionar ou atualizar pacotes, atualize o catálogo, gere novamente sua assinatura Ed25519 e valide os arquivos antes de publicar as alterações.
