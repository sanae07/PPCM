
#include <stdio.h>

int main() {
    int a, b, x, y, r, pgcd, ppcm;

    printf("Entrer a : ");
    scanf("%d", &a);

    printf("Entrer b : ");
    scanf("%d", &b);

    x = a;
    y = b;

    // Calcul du PGCD
    while (y != 0) {
        r = x % y;
        x = y;
        y = r;
    }

    pgcd = x;
    ppcm = (a * b) / pgcd;

    printf("Le PPCM de %d et %d est : %d\n", a, b, ppcm);

    return 0;
}
