# CLI Reference

## Usage

```sh
demo_shield_core [options]
```

## Options

| Option | Description | Défaut |
|---|---|---|
| `--scenario <name>` | Nom du scénario dans `config/scenarios/` | `basic` |
| `--ticks <n>` | Nombre de ticks de la boucle | `200` |
| `--frequency <hz>` | Fréquence de la boucle en Hz | `50` |
| `--seed <n>` | Seed pour le générateur aléatoire | `time()` |
| `--no-injection` | Désactive l'injection de pannes | `false` |
| `--verbose` | Affiche le détail de chaque tick | `false` |
| `--output <file>` | Exporte les métriques au format JSON | — |
| `--config <file>` | Chemin vers le fichier de configuration | `config/default.yaml` |
| `--list-scenarios` | Liste les scénarios disponibles | — |
| `--help` | Affiche l'aide | — |

## Exemples

```sh
# Lancement par défaut
./build/src/demo_shield_core

# Scénario avancé, 500 ticks à 100 Hz
./build/src/demo_shield_core --scenario advanced --ticks 500 --frequency 100

# Mode nominal sans injection (validation)
./build/src/demo_shield_core --scenario nominal --no-injection

# Export des métriques pour analyse
./build/src/demo_shield_core --output /tmp/demo-metrics.json

# Mode verbose avec seed fixe (reproductible)
./build/src/demo_shield_core --seed 42 --verbose
```

## Codes de sortie

| Code | Signification |
|---|---|
| `0` | Succès — démo terminée nominalement |
| `1` | Erreur de configuration (fichier introuvable, YAML invalide) |
| `2` | Erreur d'exécution (timeout recovery, panne non récupérable) |
