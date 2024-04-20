# Create ML Tutorial 

## **​​Overview**

Create ML is an app and framework for macOS that allows developers to train and evaluate machine learning models with minimal coding. It's geared towards simplifying the process of machine learning model creation for developers without extensive data science expertise.

In this tutorial, we will focus on building an iOS application that uses Create ML for real-time emotion recognition from facial images. This involves integrating a pre-trained machine learning model to classify emotions based on facial expressions captured through the camera or selected from the photo library. You can view how the demo app works with this link :[AppDemo - YouTube](https://www.youtube.com/watch?v=3OPJXh7ww_I)

## **Getting started**

To create a Create ML project, you will need the latest version of Xcode installed on your computer. You do not need to install any other dependencies. To install Xcode, you would go to the app store and install it there.

## **Step-by-step coding instructions**

_<span style="text-decoration:underline;">**_Creating the Model Project_**</span>_

To create a Create ML model, you will need to open Xcode. Once opened, you will navigate to the left hand corner, where it says Xcode. Click on that, and it should show a drop down menu. Next, you will click on “open developer tools” and select Create ML. Refer to Figure 1. 

![Picture1](https://github.com/kcreech20/SemesterProj/assets/147449099/925b04d8-f23c-4f3d-b381-d2f8048feb39)



_Figure 1: Creating an ML Project_

This will show a pop up where you will create your model. You will be prompted to pick a project or create a new document. We will create a new document. This will then take you to a screen where you can choose the type of model you want to create, as seen in Figure 2. We will pick image classification since we are doing image classification.


![Picture2](https://github.com/kcreech20/SemesterProj/assets/147449099/ce91d04a-7028-4228-ba86-6231abaa15f6)



_Figure 2: Choosing an ML Model_
<br><br>


_<span style="text-decoration:underline;">**_Data Collection_** </span>_

The next step, I would say, is the most time consuming. You need to collect data for your model to use. Since we are using image classification to classify emotions, we need to find images of people that we can manually classify as a certain emotion. I kept it simple and only focused on 4 basic emotions; happy, sad, angry, and neutral. You can also use an already existing database, but I did not find any that worked with our app or didn't require permission from someone to use it. To fill this database with pictures, I went to Google Images, Pinterest, Adobe Stock, and used my own images. When I found an image I thought would work with an emotion,I saved the image and added it to a folder with that specific emotion as the label. Be sure, when collecting data, to label your folders with what you want those specific images to be classified as. The model will use those titles as classes to classify images. For example, my folder names were Happy, Sad, Angry, and Neutral, as shown in Figure 3. 

![Picture3](https://github.com/kcreech20/SemesterProj/assets/147449099/1df8ea4f-a873-4d41-a4d7-c77086477584)

_Figure 3: Organizing Database_

Another thing to note is that, specifically while collecting images of people, make sure you are collecting images of all races and genders. You also want to get different angles, but primarily have the subject  facing straight forward. You should also try to incorporate different lighting. I found that when using stock photos, the model did well with classifying other stock photos but was bad at classifying regular photos i had taken on my phone. It's recommended to have 50 images for each class. Once all your data has been collected, place all the folders into a singular folder with a name. Unlike the other folders, this title does not matter. I named my folder Expressions, which you can see is the parent folder in Figure 3.

These are some examples of photos I used in my database.


<table>
  <tr>
   <td>

![Picture4](https://github.com/kcreech20/SemesterProj/assets/147449099/8bbf67de-e989-4fbc-a8ec-27dea44d6047)

Angry
  
   <td>

![Picture5](https://github.com/kcreech20/SemesterProj/assets/147449099/68b7a0b3-482e-4b43-bf38-2c63e1392c21)

Happy
 
   <td>

![Picture6](https://github.com/kcreech20/SemesterProj/assets/147449099/470a8416-b793-4654-8fdb-460c9c936b9d)

Neutral
   </td>
  </tr>
</table>
<br><br>


_<span style="text-decoration:underline;">**_Increasing Accuracy_**</span>_

Inaccuracy is a common issue when building models. Even though the model performs well on training data, it performs poorly in real-world situations. There are two explanations for this. Initially, it is possible that the training data is not reflective of the actual world, which would prevent the model from generalizing beyond its training instances. Secondly, the model may be overfitted, which means that it is too closely adjusted to the noise and anomalies in the training set, which degrades the model's performance on fresh data.  To help increase the accuracy of the model, Create ML has an iteration button that you can increase and decrease. As shown in Figure 4, it also has a check list of augmentations that you can check off to try and increase the accuracy of the data. This should help simulate real world situations.

![Picture7](https://github.com/kcreech20/SemesterProj/assets/147449099/ed9b5f4a-40ed-4951-a0fb-e791430898c5)

_Figure 4: Increasing Model Accuracy_
<br><br>


_<span style="text-decoration:underline;">**_Training Data_**</span>_

Create ML makes it very easy to train your model. All you have to do is press the train button in the left corner (refer to Figure 5). After pressing train, it will start to train the data, which may take a few minutes depending on how much data you have. After the training is done, you can view the results of the training. Figure 4 displays the training results of my model.

![Picture8](https://github.com/kcreech20/SemesterProj/assets/147449099/5f8c6f8c-8b85-415c-8e9f-505ebe4da82b)

_Figure 5: Model Training Accuracy Output_

You will also be given a window to test your model live with real time classification. You can also drag and drop images into this section just to give you an idea of how well your model is trained. Figure 6 provides an example of the live preview feature. That's me holding my Ipad up to the camera with a picture of BTS’s Jungkook smiling. As you can see it correctly classifies the image.

![Picture9](https://github.com/kcreech20/SemesterProj/assets/147449099/d2b8675c-fe26-4578-bbe5-f4a5e5bfb573)

_Figure 6: Live Preview of Model_
<br><br>


_<span style="text-decoration:underline;">_**Integration into Xcode**_</span>_

To integrate your model into Xcode, you will need to click the output at the top. Once there, you will see a button that says “Get” in the right hand corner. You will press this, and you will save the model as a Core ML file (.mlmodel file). Core ML is what's used to easily integrate the model into an iOS application. You can also use a pretrained model and use Core ML to easily transfer the model to an iOS application.

![Picture10](https://github.com/kcreech20/SemesterProj/assets/147449099/88cb0622-7dbc-4bb7-9b82-a036208dc951)



_Figure 7: Exporting Model_

Next, you find the file wherever you saved it and directly drag and drop it into your project. It will have a popup after you drag and drop. You then press “Finish” in the bottom right hand corner, as shown in Figure 8. This will create two files that already have the photo taking functionality built into it.


![Picture11](https://github.com/kcreech20/SemesterProj/assets/147449099/fa517053-359b-43e2-ae44-e2236b9dfc71)

_Figure 8: Integrating Model into Code_
<br><br>


_<span style="text-decoration:underline;">_**Processing Images/ Usage**_</span>_

Once added to the project, there should have been two files (imagePicker andimageSaveManager), along with the model, that were created after pressing finish. These two files handle opening the camera and opening the photo library. It is very easy to add buttons that connect to these files and then open the camera or photo library. The last thing you will need to do to have a working classifier is implement a function that will preprocess the images so that they fit into what the model needs/the parameters it was training with. To find the size of the images that the model has been using to train, go to output → predictions, and there will be an input and an output section that will give you more details about the model. Refer to Figure 9.


![Picture15](https://github.com/kcreech20/SemesterProj/assets/147449099/faf10fe3-0221-4f11-9fd3-0c27dd26b5e9)

_Figure 9: Model Details_

This is the code I use to actually preprocess the images:
<br><br>



        func classifyImage() { guard let selectedImage = selectedImage,
              let ciImage = CIImage(image: selectedImage),

              let model = try? VNCoreMLModel(for: CoreMLClassifier().model) else {

            self.classificationLabel = "Unable to classify image or load model."

            return

        }

        

        // Convert the image orientation from UIImageOrientation to CGImagePropertyOrientation.

        let orientation = CGImagePropertyOrientation(rawValue: UInt32(selectedImage.imageOrientation.rawValue)) ?? .up

        

        // Create a Core ML request with the loaded model and handle the results asynchronously.

        let request = VNCoreMLRequest(model: model) { request, error in

            // Process the result on the main thread because it involves UI updates.

            DispatchQueue.main.async {

                // Cast the result to an array of VNClassificationObservation and get the most confident result.

                if let results = request.results **as**? [VNClassificationObservation],

                   let topResult = results.first {

                    // Handle the top classification result. We only want to display the most confident classifcation

                    self.handleClassificationResult(topResult)

                } else {

                    // If no results are obtained, update the UI with an error message.

                    self.classificationLabel = "Unable to classify image."

                }

            }

        }

        // Create a handler to perform the Core ML request using the selected image and its orientation.

        let handler = VNImageRequestHandler(ciImage: ciImage, orientation: orientation)

        do {

            // Perform the request with the image handler.

            try handler.perform([request])

        } catch {

            // Handle any errors in the request execution by updating the UI with an error message.

            DispatchQueue.main.async {

                self.classificationLabel = "Error: \(error.localizedDescription)"

            }

        }

    }

    \\ Handles the classification result by updating the UI 

    private func handleClassificationResult(_ result: VNClassificationObservation) {

        \\ Update the UI with the classification result and its confidence level formatted as a percentage.

        self.classificationLabel = String(format: "%@: %.2f%%", result.identifier, result.confidence * 100)

       

    }

This code preprocesses the image, classifies the image, and returns a single classification result instead of multiple. You can then use that classification to perform whatever functionality you want based on the classification outcome. In my case, I created a function that fetched a YouTube URL based on the classification result, which was then displayed in a Youtube view on the app and allowed the user to play said YouTube video directly within the app.

## **Further Discussion/Conclusions**. 

In this tutorial, we've built an iOS application that utilizes Create ML to recognize emotions from facial expressions in images.

Third-Party Machine Learning Frameworks: Developers looking for alternatives to Create ML might consider using TensorFlow Lite for on-device machine learning. It supports more platforms and often has more frequent updates for new features.

_<span style="text-decoration:underline;">Source Code:</span>_

https://github.com/kcreech20/SemesterProj.git

## **See Also**

_<span style="text-decoration:underline;">_**_Create ML Links:_**_</span>_

Apple’s Create ML Documentation: [https://developer.apple.com/documentation/createml](https://developer.apple.com/documentation/createml)

Apple’s Create ML Overview page:[https://developer.apple.com/machine-learning/create-ml/](https://developer.apple.com/machine-learning/create-ml/)

_<span style="text-decoration:underline;">**_Core ML Links:_**</span>_

Kodeco CoreML Tutorial: [https://www.kodeco.com/7960296-core-ml-and-vision-tutorial-on-device-training-on-ios](https://www.kodeco.com/7960296-core-ml-and-vision-tutorial-on-device-training-on-ios)

Apple’s CoreML Video Insights:[https://developer.apple.com/videos/ml-vision](https://developer.apple.com/videos/ml-vision)

iOS Academy’s CoreML Basics:[https://www.youtube.com/watch?v=OxKHt1NwOHw](https://www.youtube.com/watch?v=OxKHt1NwOHw)
