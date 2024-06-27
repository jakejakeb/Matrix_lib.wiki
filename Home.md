# Mat2D Class Documentation

## Overview
Mat2D is a C++ template class for a 2D matrix that supports various matrix operations such as addition, multiplication, transposition, determinant calculation, and more.

## Class Definition
## Header Includes

    #include <vector>
    #include <iostream>
    #include <iomanip>
    #include <cassert>
    #include <functional>
    #include <cstdlib>
    #include <cmath>
    #include <utility>


## Class Template Declaration
    template <typename Type>
    class Mat2D
    {
    public:
        size_t _cols, _rows;
        std::vector<Type> _vals;
    
        // Constructor and member function declarations...
    };


## Constructors
Default Constructor
The default constructor initializes an empty matrix with zero rows and columns.

	Mat2D() : _cols(0), _rows(0), _vals({}) {}


## Parameterized Constructor
This constructor initializes a matrix with the specified number of columns and rows, filling it with default values of the Type.

	Mat2D(size_t cols, size_t rows) : _cols(cols), _rows(rows), _vals({}) {
    		_vals.resize(rows * cols, Type());
	}


## Member Functions
Access Element
The at function provides access to the element at the specified column and row.

	Type& at(size_t col, size_t row) {
		return _vals[row * _cols + col];
	}


## Check if Square
The isSquare function checks if the matrix is square (i.e., the number of rows equals the number of columns).

	bool isSquare() {
    		return _rows == _cols;
	}


## Matrix Negation
The negative function returns a new matrix that is the negation of the current matrix.

    Mat2D negetive() {
        Mat2D output(_cols, _rows);
        for (size_t y = 0; y < output._rows; y++)
            for (size_t x = 0; x < output._cols; x++) {
                output.at(x, y) = -at(x, y);
            }
        return output;
    }


## Matrix Multiplication
The mult function multiplies the current matrix with another matrix and returns the result. This operation is only valid if the number of columns of the current matrix equals the number of rows of the target matrix.

    Mat2D mult(Mat2D& target) {
        assert(_cols == target._rows);
        Mat2D output(target._cols, _rows);
        for (size_t y = 0; y < output._rows; y++)
            for (size_t x = 0; x < output._cols; x++) {
                Type result = Type();
                for (size_t k = 0; k < _cols; k++)
                    result += at(k, y) * target.at(x, k);
                output.at(x, y) = result;
            }
        return output;
    }


## Element-wise Multiplication
The multElem function performs element-wise multiplication with another matrix of the same dimensions and returns the result.

    Mat2D multElem(Mat2D& target) {
        assert(_rows == target._rows && _cols == target._cols);
        Mat2D output(_cols, _rows);
        for (size_t y = 0; y < output._rows; y++)
            for (size_t x = 0; x < output._cols; x++) {
                output.at(x, y) = at(x, y) * target.at(x, y);
            }
        return output;
    }


## Matrix Addition
The add function adds another matrix of the same dimensions to the current matrix and returns the result.

    Mat2D add(Mat2D& target) {
        assert(_rows == target._rows && _cols == target._cols);
        Mat2D output(_cols, _rows);
        for (size_t y = 0; y < output._rows; y++)
            for (size_t x = 0; x < output._cols; x++) {
                output.at(x, y) = at(x, y) + target.at(x, y);
            }
        return output;
    }


## Apply Function to Each Element
The applyFunction function applies a given function to each element of the matrix and returns the result.

    Mat2D applyFunction(std::function<Type(const Type&)> func) {
        Mat2D output(_cols, _rows);
        for (size_t y = 0; y < output._rows; y++)
            for (size_t x = 0; x < output._cols; x++) {
                output.at(x, y) = func(at(x, y));
            }
        return output;
    }


## Multiply by Scalar
The multScaler function multiplies each element of the matrix by a given scalar value.

    Mat2D multScaler(float s) {
        Mat2D output(_cols, _rows);
        for (size_t y = 0; y < output._rows; y++)
            for (size_t x = 0; x < output._cols; x++) {
                output.at(x, y) = at(x, y) * s;
            }
        return output;
    }


## Add Scalar
The addScaler function adds a given scalar value to each element of the matrix.

    Mat2D addScaler(float s) {
        Mat2D output(_cols, _rows);
        for (size_t y = 0; y < output._rows; y++)
            for (size_t x = 0; x < output._cols; x++) {
                output.at(x, y) = at(x, y) + s;
            }
        return output;
    }


## Transpose Matrix
The transpose function returns the transpose of the current matrix.

    Mat2D transpose() {
        Mat2D output(_rows, _cols);
        for (size_t y = 0; y < _rows; y++)
            for (size_t x = 0; x < _cols; x++) {
                output.at(y, x) = at(x, y);
            }
        return output;
    }


## Cofactor Matrix
The cofactor function returns the cofactor matrix by removing the specified row and column.

    Mat2D cofactor(size_t col, size_t row) {
        Mat2D output(_cols - 1, _rows - 1);
        size_t i = 0;
        for (size_t y = 0; y < _rows; y++)
            for (size_t x = 0; x < _cols; x++) {
                if (x == col || y == row) continue;
                output._vals[i++] = at(x, y);
            }
        return output;
    }


## Determinant
The determinant function calculates and returns the determinant of the matrix. This function is only valid for square matrices.

    Type determinant() {
        assert(_rows == _cols);
        Type output = Type();

        if (_rows == 1)
            return _vals[0];
        else {
            int sign = 1;
            for (size_t x = 0; x < _cols; x++) {
                output += sign * at(x, 0) * cofactor(x, 0).determinant();
                sign *= -1;
            }
        }
        return output;
    }


## Adjoint Matrix
The adjoint function calculates and returns the adjoint of the matrix. This function is only valid for square matrices.

    Mat2D adjoint() {
        assert(_rows == _cols);
        Mat2D output(_cols, _rows);
        int sign = 1;
        for (size_t y = 0; y < _rows; y++)
            for (size_t x = 0; x < _cols; x++) {
                output.at(x, y) = sign * cofactor(x, y).determinant();
                sign *= -1;
            }
        output = output.transpose();

        return output;
    }


## Inverse Matrix
The inverse function calculates and returns the inverse of the matrix. This function is only valid for square matrices.

    Mat2D inverse() {
        Mat2D adj = adjoint();
        Type factor = determinant();
        for (size_t y = 0; y < adj._cols; y++)
            for (size_t x = 0; x < adj._rows; x++) {
                adj.at(x, y) = adj.at(x, y) / factor;
            }
        return adj;
    }


## Printing the Matrix
The print function prints the matrix to the console.

    void print() {
        for (size_t y = 0; y < _rows; y++) {
            for (size_t x = 0; x < _cols; x++)
                std::cout << std::setw(1) << at(x, y) << " ";
            std::cout << std::endl;
        }
        std::cout << std::endl;
    }


# Usage Examples
## Creating a Matrix

    Mat2D<int> mat(3, 3); // Creates a 3x3 matrix of integers


## Setting and Getting Elements

    mat.at(0, 0) = 1;
    int val = mat.at(0, 0); // val will be 1


## Printing a Matrix

    Mat2D<int> mat1(2, 2);
    Mat2D<int> mat2(2, 2);
    // Initialize mat1 and mat2
    Mat2D<int> result = mat1.add(mat2);


## Multiplying Two Matrices

    Mat2D<int> mat1(2, 3);
    Mat2D<int> mat2(3, 2);
    // Initialize mat1 and mat2
    Mat2D<int> result = mat1.mult(mat2);


## Calculating the Determinant

    Mat2D<int> mat(3, 3);
    // Initialize mat
    int det = mat.determinant();


## Inverting a Matrix

    Mat2D<int> mat(3, 3);
    // Initialize mat
    Mat2D<int> inv = mat.inverse();
