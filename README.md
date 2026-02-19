# Bubble-Sort
Repositorio que irei guardar meus codigos Bubble Sort da melhor aula que terei em minha vida!!
#include <stdio.h>
#include <stdlib.h>

int comparacoes = 0;  // Contador global
int trocas = 0;       // Contador global

void bubbleSort(int v[], int n) {
    int i, j;
    int HouveTroca;

    for(i= 0; i<n-1; i++){
            HouveTroca = 0;

        for(j=0; j<n-i-1; j++){
            comparacoes++;
            if(v[j] > v[j+1]){
                int aux = v[j];
                v[j] = v[j+1];
                v[j+1] = aux;
                HouveTroca = 1;
                trocas++;
            }
        }
        if(HouveTroca==0){
            break;
        }
    }
}
void BubbleInvert(int v[], int n){
    int i, j;
    int HouveTroca;

    int comparacoes = 0;
    int trocas = 0;

    for(i= 0; i<n-1; i++){
            HouveTroca = 0;

        for(j=0; j<n-i-1; j++){
            comparacoes++;
            if(v[j] < v[j+1]){
                int aux = v[j];
                v[j] = v[j+1];
                v[j+1] = aux;
                HouveTroca = 1;
                trocas++;
            }
        }
        if(HouveTroca==0){
            break;
        }
    }
}

void imprimirVetor(int v[], int n) {
    for(int i = 0; i < n; i++)
        printf("%d ", v[i]);
    printf("\n");
}

int main() {
    int dados[] = {64, 34, 25, 12, 22, 11, 90};
    int n = 7;

    printf("Vetor original: ");
    imprimirVetor(dados, n);

    bubbleSort(dados, n);

    printf("Vetor ordenado: ");
    imprimirVetor(dados, n);
    printf("Comparações: %d | Trocas: %d\n", comparacoes, trocas);


    printf("Vetor original: ");
    imprimirVetor(dados, n);

    BubbleInvert(dados, n);

    printf("Vetor Invertido: ");
    imprimirVetor(dados, n);
    printf("Comparações: %d | Trocas: %d\n", comparacoes, trocas);

    return 0;
}
