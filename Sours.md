#include <iostream>

#include <cstdlib>

int main (){

int check = 0;

int const number = 10;

int mass [number] = {0};

std::cout << "Massive -\t";

for (int i = 0; i < number; i++){

mass [i] = rand() % 100;

std::cout<< mass [i];

if (i < number-1){

std::cout << " , ";}

else { std::cout << " .\n";}

}

for (int j = 0; j < number-1; j++){

int p = 0;

for (int i = 0; i < number-1; i++){

if (mass [i] < mass [i+1]){

int x = mass [i+1];

mass [i+1] = mass [i];

mass [i] = x;

p++;

check++;

}}

for (int i = 0; i < number; i++){

std::cout << mass [i];

if (i < number-1){

std::cout << " , ";}

else { std::cout << " .\n";}

}

if (p == 0){

break;}}

std::cout << "Maximum - " << mass [0] <<".\n";

std::cout << "Minimum - " << mass [number-1] <<".\n";

std::cout << check;

}
