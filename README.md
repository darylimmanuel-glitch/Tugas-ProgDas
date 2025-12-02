# Tugas User Defined Function
    #include <iostream>
    #include <cmath>

    using namespace std;

    const double pi = 3.1416;

    double jarak(double x1, double y1, double x2, double y2) {
	    return sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2));
    }

    double radius(double x1, double y1, double x2, double y2) {
    	return jarak(x1, y1, x2, y2);
    }

    double keliling(double r) {
    	return 2 * pi * r;
    }

    double luas(double r) {
	    return pi * pow(r, 2);
    }

    int main() {
    	double x1, y1;
    	double x2, y2;

    	cout << "Masukkan koordinat titik pusat (x1 y1): ";
    	cin >> x1 >> y1;

    	cout << "Masukkan koordinat titik pada lingkaran: ";
    	cin >> x2 >> y2;

    	double r = radius(x1, y1, x2, y2);
    	double diameter = 2 * r;
    	double hasil_keliling = keliling(r);
    	double hasil_luas = luas(r);

    	cout << "Radius: " << r << endl;
    	cout << "Diameter: " << diameter << endl;
	    cout << "Keliling: " << hasil_keliling << endl;
	    cout << "Luas: " << hasil_luas << endl;

    	return 0;
    }
