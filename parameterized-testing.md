# parameterized testing
## test file
```
import unittest

from tennis import tennis_score

class TennisTest(unittest.TestCase):
    def test_even_scores_zero_points(self):
        self.assert_tennis_score("Love-All",0,0)

    def test_even_scores_one_point(self):
        self.assert_tennis_score("Fifteen-All",1,1)

    def test_even_scores_two_points(self):
        self.assert_tennis_score("Thirty-All",2,2)

    def assert_tennis_score(self, expected_score, player1_points, player2_points ):
        self.assertEqual(expected_score,tennis_score(player1_points,player2_points))

if __name__ == '__main__':
    unittest.main()
```

## source code : 
```
score_names=["Love","Fifteen","Thirty"]
def tennis_score(player1_points, player2_points):
    return "{0}-All".format(score_names[player1_points])
```
