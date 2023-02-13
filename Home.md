Welcome to the dummy-share wiki!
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

    # create a dictionary to store values from the array of objects
    array_of_objects_dict = {}
    for obj in array_of_objects:
        array_of_objects_dict[obj["id"]] = obj

    for i, row in enumerate(csv_reader):
        obj = array_of_objects_dict[int(row[0])]
        for j, header_value in enumerate(header):
            if row[j] != str(obj[header_value]):
                return False

    return True

# call the function
result = compare_csv_to_array(csv_response, array_of_objects)
print(result) # True



import axios from 'axios';

async function callSoapEndpoint() {
  const soapRequest = `
    <soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
      <soap:Header/>
      <soap:Body>
        <!-- Your SOAP Request Body -->
      </soap:Body>
    </soap:Envelope>
  `;

  const response = await axios.post('http://example.com/soap', soapRequest, {
    headers: {
      'Content-Type': 'text/xml',
      'SOAPAction': 'your-soap-action'
    }
  });

  console.log(response.data);
}



<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Body>
    <GetWeather xmlns="http://example.com/weather">
      <City>Seattle</City>
    </GetWeather>
  </soap:Body>
</soap:Envelope>

