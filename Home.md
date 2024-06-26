Welcome to the def roman_to_decimal(roman_numeral):
    roman_dict = {'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000}
    decimal_num = 0
    prev_value = 0

    for numeral in roman_numeral:
        current_value = roman_dict[numeral]
        if current_value > prev_value:
            decimal_num += current_value - 2 * prev_value
        else:
            decimal_num += current_value
        prev_value = current_value

    return decimal_num

roman_num = str(input())
decimal_num = roman_to_decimal(roman_num)

with open('decimal_number.txt', 'w') as file:
    file.write(str(decimal_num))