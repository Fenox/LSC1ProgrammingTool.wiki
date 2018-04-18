Die Fehlersuche enthält Methoden mit denen Inkonsistenzen in der Datenbank gefunden werden können. Diese Inkonsistenzen können sein:
# Waisen
Waisen sind Elemente die nicht Referenziert sind, z.B. die Position tpos90, die in keinem Schritt eines Jobs genutzt wird.
1. **Positions-Waisen**: Elemente in tpos die keinem Job zugeordnet sind.
2. **ProcLaser- und ProcRobot-Waisen**: Elemente in tproclaser and tprocrobot die keinem Schritt in tjobdata zugeordnet sind. ProcLaser- und ProcRobot-Waisen sollten immer zusammen auftreten.
3. **Frame-Waisen**: Elemente in tfram die keinem Job zugeordnet sind.
4. **PLC-Waisen**: Elemente in tprocplc die keinem Job zugeordnet sind.
5. **Pulse-Waisen**: Elemente in tprocpulse die keinem Job zugeordnet sind.
6. **Turn-Waisen**: Elemente in tprocturn die keinem Job zugeordnet sind.