#include <iostream>

#include <cstdlib>

int main (){

int check = 0;

int const number = 10;

int mass [number] = {0};

std::cout << "Massive before -\t";

for (int i = 0; i < number; i++){

mass [i] = rand() % 100;

std::cout<< mass [i]<< "\t";

}

std::cout << "\n";

std::cout << "Massive after - \t";

for (int j = 0 ; j < number-1; j++){

int p = 0;

for (int i = 0; i < number-1; i++){

if (mass [i-1] < mass [i]){

int x = mass [i];

mass [i] = mass [i-1];

mass [i-1] = x;

p++;

check++;

}}

for (int t = 0; t < number-1; t++){

if (p == 0){

break;}

}};

for (int i = 0; i < number; i++){

std::cout<< mass [i]<< "\t";}

std::cout << "\n";

std::cout << check;

}
