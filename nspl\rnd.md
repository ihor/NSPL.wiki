Helps to pick random items from sequences of data

* [choice](#choicesequence)
* [weightedChoice](#weightedchoiceweightpairs)
* [sample](#samplepopulation-length-preservekeys--false)

***

##### choice($sequence)

Returns a random item from a non-empty sequence

##### weightedChoice($weightPairs)

Returns a random item from a non-empty sequence of items with associated weights presented as pairs (item, weight)

```php
use function \nspl\rnd\weightedChoice;
use function \nspl\a\pairs;

$nextPet = weightedChoice([['cat', 20], ['hamster', 30], ['dog', 50]]);
$nextFavouriteColor = weightedChoice(pairs(array(
    'red' => 0.2,
    'green' => 0.3,
    'blue' => 0.5,
)));
```

##### sample($population, $length, $preserveKeys = false)

Returns a k length list of unique items chosen from the population sequence

Check more ```\nspl\rnd``` examples [here](https://github.com/ihor/Nspl/blob/master/examples/rnd.php).