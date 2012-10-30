We use github issues for all issue tracking, with a combination of milestones and tagging organizing things. The milestones line up with our roadmap, so not all bugs will have a milestone attached. The tags are set up like so:

* **priority** (1 - 4)  
  Every bug should be assigned a single priority, which should be used to measure the severity 
  of an issue within it's milestone. Issues without milestones are given a best guess priority 
  that can be used to comb through all the "coming later" issues against their importance 
  *right now* to the project. 
* **type** (multiple)  
  Each issue should be given a single type. If an issue touches multiple types, it's assigned 
  to the type it feels most a part of. Not precise science, but these are meant as filters. 
* **bug**  
  This is for something that is broken against the intended behavior, generally something that's
  crept through tests and been discovered after it was once working. 
* **critical**  
  Something that cannot slip to another milestone. Critical issues should delay any release 
  and be fixed before the release is considered final.  
* **first commit**    
  A filter for issues that would make a good starting point for new developers. Doesn't mean
  stay away, but we should tag things that are easy-ish fixes as a way to welcome new people.
* **pending review**  
  This tag should be applied to all newly submitted issues so we can review incoming issues, 
  provide context, and verify them before assigning them to a milestone. 