from dataclasses import dataclass, asdict, replace
import json

@dataclass(frozen=True, slots=True, order=True)
class Livre:
    prix: float
    titre: str
    auteur: str
    annee: int

    def to_json(self):
        return json.dumps(asdict(self), ensure_ascii=False)

    def promo(self, prix_reduit):
        return replace(self, prix=prix_reduit)


def from_json(chaine):
    data = json.loads(chaine)
    return Livre(
        prix=data["prix"],
        titre=data["titre"],
        auteur=data["auteur"],
        annee=data["annee"]
    )


if __name__ == "__main__":
    livre = Livre(9.90, "1984", "George Orwell", 1949)
    print(livre.to_json())
    livre_promo = livre.promo(5.00)
    print(livre_promo.to_json())
    print(livre < livre_promo)
    livre2 = from_json(livre.to_json())
    print(livre2)
