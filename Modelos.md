from django.db import models

class Movie(models.Model):
    title = models.CharField(max_length=255)
    description = models.TextField()
    image = models.ImageField(upload_to='movies/', null=True, blank=True)
    url = models.URLField(blank=True)

    def __str__(self):
        return self.title