Sandi Barr created some neat code that will add Instructor, Speaker, Organizer, and Teaching Assistant volunteer badges to a volunteer automatically.  The badges look like this.


<img src="assets/volunteer-badges.png">

The code looks like this:

```html
 #volunteers.html
 
 ...
      <!-- Lana's volunteer info -->
      <div class="col-sm-6 col-lg-3">
          <div class="text-center">
            <img class="img-rounded bio-pic" src="img/volunteers/lanay.jpg">
            <h3>Lana Yager</h3>
          </div>
          <div class="bio-container">
            <input type="checkbox" class="clamp-toggle" id="clamp-toggle-lana"/>
            <p class="bio ellipsis-container clamped">
            
            <!-- Lana was an organizer and teacher, so add the badge-organizer and badget-instructor class name -->
              <span class="badges badge-organizer badge-instructor"></span>
              
              <label class="ellipsis" for="clamp-toggle-lana">
                Lana Yager had a goal to bring Girls Who Code to Omaha and was fortunate to help make that happen in 2016.  She was awarded the AIM for Brilliance Tech Educator Award for 2016.  Lana became a teacher after working more than 20 years working in business and IT and now teaches Computer Science at Omaha South High.  She is excited to be able to continue introducing girls to programming while teaching an AP Computer Science for an 'all girls' class at South.
              </label>
            </p>
          </div>
        </div>
        <!-- end of Lana's info -->
        
        <!-- Shonna's info -->
        <div class="col-sm-6 col-lg-3">
          <div class="text-center">
            <img class="img-rounded bio-pic" src="img/volunteers/shonna-3.png">
            <h3>Shonna Dorsey</h3>
          </div>
          <div class="bio-container">
            <input type="checkbox" class="clamp-toggle" id="clamp-toggle-shonna"/>
            <p class="bio ellipsis-container clamped">
            
            <!-- Add the badge-organizer class name -->
              <span class="badges badge-organizer"></span>
              
              <label class="ellipsis" for="clamp-toggle-shonna">
                I love spending my time on projects where everyone benefits and Omaha Girls Who Code represents an excellent example of getting together for good. I am proud to be a part of group which includes individuals from different backgrounds, with different experiences with one thing in common - we are all on a mission to increase the numbers of women in tech. Omaha Girls Who Code has provided opportunities for us to share our strengths as well as grow professionally and personally. I look forward to continuing to support this initiative by sharing my contacts, interest in social media and gift of fundraising for causes I am passionate about.
              </label>
            </p>
          </div>
        </div>
        <!-- end of Shonna's info -->

```

The four badge types are `badge-instructor`, `badge-ta`, `badge-organizer`, `badge-speaker`.  

Copy the html code of a single volunteer and paste it elsewhere on the volunteer page.  Add the new volunteer's picture to the img/volunteers folder and name it accordingly.  Update the html code of the single volunteer to have the information of the new volunteer.  And add the appropriate badge(s) for the new volunteer to the span, so that the badge appears.

You can use Rawgit or open a local copy of the volunteers.html file to see what the results look like.