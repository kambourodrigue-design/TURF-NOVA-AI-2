# V2.4 — correction backtest

- Historique PMU daté en timestamp désormais lu (il était entièrement écarté).
- Courses sans les 4 premières places : marquées « incomplet », exclues des taux.
- « restantes » ne compte plus les courses abandonnées ou incomplètes.
- Le mode auto ne s’arrête plus sur un lot en erreur.
- Version moteur 2.4.0 : relancer le backtest puis la calibration.
