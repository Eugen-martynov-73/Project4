#include <iostream>

#include <cstdlib>

int main (){

int const number_1 = 3;

int const number_2 = 6;

int mass [number_1] [number_2] = {0};

std::cout << "Massive \n";

for (int j = 0; j < number_1; j++){

for (int i = 0; i < number_2; i++){

mass [j][i] = rand() % 100;

std::cout<< mass [j][i]<<"\t";

};

std::cout<<"\n";};

int x1 {0};

int x2 {0};

int y1 {0};

int y2 {0};

for (int j = 0; j < number_1-1; j++){

for (int i = 0; i < number_2-1; i++){

if (mass [j][i] < mass [j][i+1])

{

x1 = mass [j][i+1];

y1 = mass [j][i];}

else {

x1 = mass [j][i];

y2 = mass [j][i+1];

}};

if (x1 > x2) {

x2 = x1;}

if (y1 < y2) {

y2 = y1;}

}

std::cout << "Max - \t" << x2 << "\n";

std::cout << "Min - \t" << y2;

}
