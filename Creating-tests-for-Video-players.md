

### Assert a video plays automatically

```
	public void the_video_hero_banner_will_play_automatically() throws Throwable {
		
		if (driver.findElement(By.xpath("//span[@class='plyr__progress']/input[@class='plyr__progress--seek']")).getAttribute("value") != null){
			System.out.println("Video is playing");
		}
		else {
			System.out.println("Video does not play");
		}
	}
```

A better way of doing this is using an assertion that will fail the run if the condition is not met

```
	public void the_video_hero_banner_will_play_automatically() throws Throwable {		
		Assert.assertTrue(driver.findElement(By.xpath("//span[@class='plyr__progress']/input[@class='plyr__progress--seek']")).getAttribute("value") != null);
	}
```

The last part of the assertion '!= null' asserts that the video running time is not 0:00.  != means is not equal to.
If we want to check it is 0:00 for example if the video is not meant to auto play. Change '!= null' to '== null').

After using the Page object model the code appears as follows:

```
	@Then("^the video hero banner will play automatically$")
	public void the_video_hero_banner_will_play_automatically() throws Throwable {
		careersHomePage = new CareersHomePage(driver);
		careersHomePage.AssertHeroVideoAutoPlay();
	}
```