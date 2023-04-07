| Campo                                 | Tipo    | Descrição                                                    |
|---------------------------------------|---------|--------------------------------------------------------------|
| id                                    | string  | ID da arma                                                   |
| displayName                          | string  | Nome da arma                                                 |
| category                              | string  | Categoria da arma (pistols, smgs, rifles, shotguns, snipers, heavy)|
| defaultSkinId                         | string  | ID da skin padrão                                            |
| displayIcon                           | string  | Ícone da arma                                                |
| assetPath                             | string  | Caminho para o modelo 3D da arma                              |
| skins                                 | objeto  | Objeto contendo todas as skins da arma                         |
| skins.{skinId}.displayName           | string  | Nome da skin                                                 |
| skins.{skinId}.displayIcon            | string  | Ícone da skin                                                |
| skins.{skinId}.levels                 | objeto  | Objeto contendo os níveis da skin                             |
| skins.{skinId}.levels.{level}.displayName | string | Nome do nível da skin                                        |
| skins.{skinId}.levels.{level}.displayIcon  | string | Ícone do nível da skin                                       |
| skins.{skinId}.levels.{level}.chromas      | objeto | Objeto contendo as variações cromáticas do nível da skin      |
| skins.{skinId}.levels.{level}.chromas.{chromaId}.displayName | string | Nome da variação cromática |
| skins.{skinId}.levels.{level}.chromas.{chromaId}.displayIcon  | string | Ícone da variação cromática |
| skins.{skinId}.levels.{level}.chromas.{chromaId}.fullRender    | string | Caminho para a renderização completa da variação cromática   |
| skins.{skinId}.levels.{level}.chromas.{chromaId}.swatch        | string | Caminho para a amostra de cores da variação cromática         |
| skins.{skinId}.levels.{level}.chromas.{chromaId}.uuid          | string | ID único da variação cromática                                |
