import csv

# array of objects
array_of_objects = [
    {"id": 1, "name": "John", "age": 30},
    {"id": 2, "name": "Jane", "age": 25},
    {"id": 3, "name": "Jim", "age": 35}
]

# CSV response
csv_response = "id,name,age\n1,John,30\n2,Jane,25\n3,Jim,35\n"

# function to compare the CSV response with the array of objects
def compare_csv_to_array(csv_response, array_of_objects):
    csv_reader = csv.reader(csv_response.splitlines())
    header = next(csv_reader)

    for i, row in enumerate(csv_reader):
        for j, header_value in enumerate(header):
            if row[j] != str(array_of_objects[i][header_value]):
                return False

    return True

# call the function
result = compare_csv_to_array(csv_response, array_of_objects)
print(result) # True
