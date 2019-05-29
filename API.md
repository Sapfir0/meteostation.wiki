
Передача в виде джсона

{
    "TempInHome": double,
    "HumInHome" = int;
    "Temperature" = int;
    "Pressure" = int;
    "WeatherDescription" = string;
    "CURRENTTIMESTAMP" = std::asctime
}

Планируется перейти к такому

{
    home: {
        "Temperature": double,
        "Humidity": int,
        "Sansity": int //возможно стоит изменить на стринг
    },
    outside: {
        "Temperature": int,
        "Pressure": int,
        "WeatherDescription": string,
        "CURRENTTIMESTAMP": std::asctime
    }
}