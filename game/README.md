# BURNLINE — Game (Unity)

Unity **2022.3.60f1** · projeto em `game/BURNLINE`

---

## Setup obrigatório antes do primeiro commit

### 1. Git LFS
Sem LFS, cada `.fbx`/`.png`/`.wav` entra inteiro no histórico e o repositório
fica inutilizável em poucos meses. O `.gitattributes` da raiz já está pronto —
falta instalar o LFS **em cada máquina**:

```bash
git lfs install
git lfs track   # confere os padrões ativos
```

> Se você commitar binários com o LFS desinstalado, eles entram como blobs
> normais **em silêncio** e só saem reescrevendo o histórico
> (`git lfs migrate import --include="*.fbx,*.png,..."`). Faça agora, enquanto
> o repositório ainda está praticamente vazio.

### 2. UnityYAMLMerge (merge de cenas e prefabs)
Sem isso, dois merges em cima da mesma cena viram conflito manual em YAML.

```bash
# Linux
git config merge.unityyamlmerge.name "Unity SmartMerge"
git config merge.unityyamlmerge.driver '/opt/Unity/Editor/Data/Tools/UnityYAMLMerge merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"'
git config merge.unityyamlmerge.recursive binary
```
Ajuste o caminho conforme a instalação (no Windows costuma ser
`C:\Program Files\Unity\Hub\Editor\<versão>\Editor\Data\Tools\UnityYAMLMerge.exe`).

### 3. Configurações do Editor já corretas
- `Asset Serialization: Force Text` ✅
- `Version Control Mode: Visible Meta Files` ✅

Sempre commite o `.meta` junto com o arquivo/pasta que ele descreve.

---

## Estrutura de `BURNLINE/Assets`

```
Assets/
├── _BURNLINE/            ← TUDO que é nosso vive aqui
│   ├── Art/
│   │   ├── Models/{Vehicles/{Cars,Bikes},Environment/Salvador,Props,Characters}
│   │   ├── Materials/  Textures/  Shaders/  VFX/  Animations/
│   ├── Audio/
│   │   ├── Music/  Voice/  Mixers/
│   │   └── SFX/{Engine,Tires,Collisions,Ambience,UI}
│   ├── Code/             ← um .asmdef por módulo
│   │   ├── Utils/  Core/  Data/  Input/  Localization/
│   │   ├── Persistence/  Networking/  Audio/
│   │   ├── Vehicles/  AI/  UI/
│   │   └── Gameplay/{Race,PoliceChase,OpenWorld,MiniGames/{Drift,Shootout,ProSwap}}
│   ├── Data/             ← ScriptableObjects de config (não código, não cena)
│   │   └── Vehicles/ Tracks/ Economy/ Upgrades/ Achievements/ GameModes/
│   ├── Prefabs/{Vehicles,Environment,UI,VFX,Systems}
│   ├── Scenes/{Bootstrap,FrontEnd,Tracks,OpenWorld,Sandbox}
│   ├── Settings/{Rendering,Quality,Input,Physics}
│   ├── Localization/Tables/
│   └── UI/{Fonts,Icons,Sprites,UXML,USS}
├── Editor/               ← ferramentas de editor (BURNLINE.Editor.asmdef)
├── Plugins/              ← binários nativos
├── ThirdParty/           ← Asset Store e código externo
├── StreamingAssets/
└── Tests/{EditMode,PlayMode}
```

### Por que o prefixo `_BURNLINE`

Pacotes da Asset Store despejam pastas na raiz de `Assets/`. Com todo o
conteúdo próprio sob um único diretório, `git status` e o Project window
continuam legíveis, e dá para saber num olhar o que é nosso e o que é de fora.

### Por que **não** existe `Assets/Resources/`

Tudo em `Resources/` entra no build sempre, sem dependência rastreável e sem
poder ser descarregado. Para um jogo com mapa aberto e catálogo de veículos,
use **Addressables**.

### Assembly Definitions

Cada pasta em `Code/` tem um `.asmdef`, com este grafo de dependências:

```
Utils ← Data ← Core ← Input, Localization, Persistence, Networking, Audio
                                    ↑
                       Vehicles ← AI ← Gameplay
                                       UI
```

Ganho real: alterar um script de UI recompila só `BURNLINE.UI`, não o projeto
inteiro. E o compilador passa a impedir que, por exemplo, `Vehicles` chame
`Gameplay` diretamente.

---

## Decisão pendente: `.blend` fora do versionamento

O `.gitignore` atual ignora `*.blend`. Isso significa que **a fonte de verdade
da arte 3D não está no repositório** — só os `.fbx` exportados. Se um `.blend`
se perder, o modelo não é mais editável.

Duas saídas:

1. **Versionar via LFS** (recomendado): remover `*.blend` do `.gitignore`. O
   `.gitattributes` já trata `.blend` como LFS.
2. **Repositório de arte separado**, com o pipeline de export documentado.

O que não funciona é a situação atual: ignorado e sem alternativa definida.
