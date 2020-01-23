
The package contains the data structures used to perform the evaluation


### class performance_tool.performance_polygons.CorrectPolygon(obj_dict: dict)
The class represents a polygon reads from the file of the ground truth


### class performance_tool.performance_polygons.ToEvaluatePolygon(obj_dict: dict)
The class represents a polygon segmented by an algorithm that must be evaluated


#### compute_intersection_over_union(to_check: performance_tool.performance_polygons.CorrectPolygon)
Given a correct polygon the method perform the intersection over the union.


* **Parameters**

    **to_check** (*CorrectPolygon*) – the correct polygon with which check the correctness of the evaluating polygon



* **Returns**

    The intersection over the union



* **Return type**

    float



#### find_best_iou(to_check_pols: [<class 'performance_tool.performance_polygons.CorrectPolygon'>])
The method return the best intersection over the union computed with several correct polygons.


* **Parameters**

    **to_check_pols** (*list*) – List of correct polygons with which compute IOU and find the best



* **Returns**

    Return a tuple corresponding to the value of the best intersection over the union and the correct polygon with which it is calculated



* **Return type**

    tuple



#### get_count_match()
Return the addend of the summation


* **Returns**

    0 if the object is not matched, 1 otherwise



* **Return type**

    int



#### is_matched()
Check the self object has already checked


* **Returns**

    Boolean value



* **Return type**

    bool
