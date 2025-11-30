from dataclasses import dataclass, asdict, replace
import json

@dataclass(frozen=True, slots=True, order=True)
class Film:
    note: float
    titre: str
    realisateur: str
    annee: int

    def __post_init__(self):
        if not (0 <= self.note <= 10):
            raise ValueError("La note doit être entre 0 et 10.")

    def to_json(self):
        return json.dumps(asdict(self), ensure_ascii=False)

    def est_classique(self):
        return self.annee < 2000

    @staticmethod
    def from_json(chaine):
        data = json.loads(chaine)
        return Film(
            note=data["note"],
            titre=data["titre"],
            realisateur=data["realisateur"],
            annee=data["annee"]
        )


if __name__ == "__main__":
    f = Film(8.5, "Inception", "Christopher Nolan", 2010)
    print(f.to_json())
    print(f.est_classique())
    g = Film.from_json(f.to_json())
    print(g)
