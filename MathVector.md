## MathVector
```cpp
LinAlg::MathVector<DataType>
```
- Represents an $n$-dimensional mathematical vector
- Internally uses a `std::vector<DataType>` to store data

### Constructors
- Default constructor; creates a `MathVector` with no elements
```cpp
MathVector::MathVector();
```
<br>

- Creates a `MathVector` with size and elements of given std::vector
```cpp
MathVector::MathVector(const std::vector<DataType>& data_in);
```
<br>

### Public methods
- Returns the data `std::vector`
```cpp
std::vector<DataType> MathVector::getData() const;
```
<br>

- Sets the data `std::vector` to `data_in`
```cpp
void MathVector::setData(const std::vector<DataType>& data_in);
```
<br>

- Returns the number of elements 
```cpp
size_t MathVector::size() const;
```
<br>

- Subscript operator overload for MathVector class, const version; returns element at position index in the data `std::vector`
```cpp
DataType MathVector::operator[](size_t index) const;
```
<br>

- Subscript operator overload for MathVector class, non-const version; returns refernce to element at position index in the data `std::vector`
```cpp
DataType& MathVector::operator[](size_t index);
```
<br>

- Returns a `MathVector` containing elements [first, last)
```cpp
MathVector<DataType> MathVector::getSubVector(const size_t first, 
	const size_t last) const;
```
<br>

- Sets section [first, last) to given `MathVector`
```cpp
void MathVector::setSubVector(const size_t first,
	const size_t last,
	const MathVector<DataType>& new_sub_vec);
```
<br>

- Scales every element of the `MathVector` by the given value
```cpp
void MathVector::scale(const DataType factor);
```
<br>

- Returns this `MathVector` with every element scaled by the given value
```cpp
MathVector<DataType> MathVector::scaled(const DataType factor) const;
```
<br>

- Returns the magnitude of the `MathVector`
```cpp
double MathVector::magnitude() const;
```
<br>

- Returns normalized unit vector form of this `MathVector`, or returns zero vector if this `MathVector` is the zero vector
```cpp
MathVector<double> MathVector::normalized() const;
```
<br>

### Operator overloads and other operations
- == operator overload for `MathVector` class; only use with integral data types
```cpp
inline bool operator==(const MathVector<DataType>& lhs,
	const MathVector<DataType>& rhs);
```
<br>

- != operator overload for MathVector class
```cpp
inline bool operator!=(const MathVector<DataType>& lhs,
	const MathVector<DataType>& rhs);
```
<br>

- Insertion operator overload for MathVector class; outputs MathVector in following format:

$v_1$ <br>
$v_2$ <br>
$\vdots$ <br>
$v_n$ <br>
```cpp
inline std::ostream& operator<<(std::ostream& stream,
	const MathVector<DataType>& vector);
```
<br>

- Addition operator overload for MathVector class; adds vectors element-wise by the mathematical definition of vector addition; throws `InvalidDimension` exception if vectors are not of equal length
```cpp
inline MathVector<DataType> operator+(const MathVector<DataType>& vec1,
	const MathVector<DataType>& vec2);
```
<br>

- Subtraction operator overload for MathVector class; subtracts vectors element-wise; throws `InvalidDimension` exception if vectors are not of equal length
```cpp
inline MathVector<DataType> operator-(const MathVector<DataType>& vec1,
  const MathVector<DataType>& vec2);
```
<br>

- Returns dot product of two given vectors; throws `InvalidDimension` exception if vectors are not of equal length
```cpp
inline DataType dotProduct(const MathVector<DataType>& vec1,
	const MathVector<DataType>& vec2);
```
<br>

- Returns cross product of two given vectors; cross product is only defined for 3-dimensional vectors, so throws `InvalidDimension` exception if vectors are not both of length 3
```cpp
inline MathVector<DataType> crossProduct(const MathVector<DataType>& vec1,
	const MathVector<DataType>& vec2);
```
<br>
