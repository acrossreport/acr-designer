# ACR Designer

[English](README.md) | [日本語](README.ja.md) | Français

ACR Designer est une application de bureau permettant de créer et de modifier des définitions de rapports ACR (AcrossReport) au format JSON.

## Fonctionnalités

- Conception de rapports (placement et réglage des bandes et des contrôles, format de papier)
- Choix entre Section et Free Canvas lors de la création d'un nouveau rapport
- Enregistrement et chargement des modèles en JSON (les JSON créés avec [ACR Generator](https://github.com/acrossreport/acr-generator) peuvent aussi être ouverts)
- Connexion aux bases de données : SQLite / SQL Server / PostgreSQL / MySQL / Oracle / Access (Access sous Windows uniquement)
- Aperçu et export en PDF, PNG et HTML
- Japonais / English / Français

## Configuration requise

| OS | Statut |
|---|---|
| Windows x64 | Pris en charge |
| Windows ARM64 | Pris en charge |
| macOS (Apple Silicon) | Pris en charge |
| macOS (Intel) | Pris en charge |
| Linux x64 | Pris en charge |
| Linux ARM64 | Pris en charge |

- Versions de Windows prises en charge : Windows 11
- macOS 14 ou version ultérieure (signé et notarisé)
- Le runtime .NET est inclus ; aucune installation séparée n'est nécessaire

## Téléchargement

Téléchargez le fichier correspondant à votre OS depuis les [Releases](https://github.com/acrossreport/acr-designer/releases).

- Windows x64 : `AcrossReportDesigner-v0.1.5-win-x64.zip` (modèles et données d'exemple inclus)
- Windows ARM64 : `AcrossReportDesigner-v0.1.5-win-arm64.zip` (modèles et données d'exemple inclus)
- macOS (Apple Silicon) : `AcrossReportDesigner-v0.1.3-macos-arm64.zip` (modèles et données d'exemple inclus)
- macOS (Intel) : `AcrossReportDesigner-v0.1.3-macos-x64.zip` (modèles et données d'exemple inclus)
- Linux x64 : `AcrossReportDesigner-v0.1.5-linux-x64.zip` (modèles et données d'exemple inclus)
- Linux ARM64 : `AcrossReportDesigner-v0.1.5-linux-arm64.zip` (modèles et données d'exemple inclus)

Windows et Linux sont en v0.1.5. macOS reste en [v0.1.3](https://github.com/acrossreport/acr-designer/releases/tag/v0.1.3), signée et notariée, mais qui ne gère pas les définitions de plusieurs pages et présente des problèmes de codes-barres corrigés dans la v0.1.4 (CODE128, NW-7, UPC-E, UPC-A et codes-barres à valeur fixe).

## Installation et lancement

1. Extrayez le fichier zip téléchargé dans le dossier de votre choix
2. Windows : lancez `AcrossReportDesigner.exe` dans le dossier extrait. Linux : lancez `chmod +x AcrossReportDesigner`, puis `./AcrossReportDesigner`. macOS : double-cliquez sur `AcrossReportDesigner.app`.

Au premier lancement, le dossier `Output` (`PDF`, `PNG`, `html`) et d'autres dossiers sont créés automatiquement à côté de l'exécutable.

Sous macOS, ces dossiers ainsi que les modèles et données d'exemple sont créés dans le dossier `AcrossReportDesigner` du Bureau. Les fichiers existants ne sont pas écrasés. Autorisez l'accès au Bureau si macOS le demande.

## Utilisation

1. Créez un nouveau rapport (Section ou Free Canvas) ou ouvrez un modèle existant (JSON)
2. Placez les bandes et les contrôles, puis réglez leurs propriétés
3. Si nécessaire, connectez-vous à une base de données et affichez l'aperçu avec les données
4. Exportez en PDF, PNG ou HTML (dossier `Output` à côté de l'exe)
5. Enregistrez le modèle en JSON

## À propos des polices

Les définitions de rapports désignent les polices par leur nom. Si une autre police est utilisée (par exemple, quand la police indiquée n'est pas installée et qu'une autre la remplace), la largeur des caractères change : le texte peut passer à la ligne ou se décaler. C'est un comportement normal. Dans ce cas, ouvrez la définition dans ACR Designer et ajustez la largeur de la zone ou la taille de la police.

## À propos de l'export

Les exports PDF et PNG sont gratuits et sans filigrane.

## Liens

- ACR Samples (modèles/données d'exemple, à essayer tout de suite) : https://github.com/acrossreport/acr-data-samples
- ACR Generator : https://github.com/acrossreport/acr-generator
- Spécification ACR (modèle JSON) : https://github.com/acrossreport/acr-spec
- Site officiel : https://acrossreport.com

## Licence

Le code source de ce logiciel n'est pas public. Veuillez consulter le fichier [LICENSE](LICENSE) pour les conditions d'utilisation.

## Contact

across.support@gmail.com

---

© Across Systems Corporation
L'architecture d'instructions de dessin intermédiaires d'ACR fait l'objet d'une demande de brevet.
