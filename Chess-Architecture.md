# Packages
* **com.leokom.games.commons**: Chess-independent notions, may evolve to common game infrastructure.
* **com.leokom.games.chess**: Chess-dependent notions.

Independence of commons from chess is verified by ArchUnit.


# Logical components
**Engine**: 'Position' (including historical information like en passant); getting valid moves from squares; generating new positions.

**Player**: interface with different implementations (potentially injectable) - this interface might be implemented by everybody

Current `Player` implementations:
* Engine-based player is `LegalPlayer`, which is based on decision makers (brains):
    - `DenormalizedBrain` was the brain selected by **default** till 0.3 inclusive;
    - `NormalizedBrain` puts extra constraint on Evaluators and is a **default** brain in 0.4. It supports depths 1 and 2 for thinking.
    - `SimpleBrain` is a 2-mover for demo and manual testing (migrated from `SimplePlayer`).
    - `RandomBrain` is using random moving policy (since 0.6)
* GUI-based Player (`WinboardPlayer`) is a player backed by some Winboard opponent. It's the integration place thanks to which I can avoid developing by own UI. It must be a careful implementation of Winboard protocol. 

