#include <iostream>
#include <windows.h>
#include <string>

using namespace std;

struct House {
    string address;
    string name;
    bool has_market;
    bool has_bread;
    bool has_soup;
    bool has_clothes;
};

void SupplyFood(House* any_house) {
    any_house->has_bread = true;
    any_house->has_soup = true;
}

void SupplyServices(House* any_house) {
    any_house->has_market = true;
    any_house->has_clothes = true;
}

int main()
{
    setlocale(LC_ALL, "Russian");


    House my_house;

    my_house.name = "Дом";
    my_house.has_bread = false;
    my_house.has_clothes = false;
    my_house.has_market = false;
    my_house.has_soup = false;

    SupplyFood(&my_house);

    SupplyServices(&my_house);

    cout << my_house.name << endl;

    if (my_house.has_clothes == true) {
        cout << "Одежда: Обеспечена" << endl;
    }
    else {
        cout << "Одежда: Отсутствует!" << endl;
    }

    if (my_house.has_bread == true) {
        cout << "Хлеб: Обеспечен" << endl;
    }
    else {
        cout << "Хлеб: Отсутствует!" << endl;
    }
    if (my_house.has_market == true) {
        cout << "Рынок: Обеспечен" << endl;
    }
    else {
        cout << "Рынок: Отсутствует! " << endl;
    }
    if (my_house.has_soup == true) {
        cout << "Суп: Обеспечен" << endl;
    }
    else {
        cout << "Суп: Отсутствует!" << endl;
    }
}
