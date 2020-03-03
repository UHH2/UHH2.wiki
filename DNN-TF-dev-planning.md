![](https://user-images.githubusercontent.com/3728382/75787615-404ca180-5d67-11ea-9fef-2dbbe3fb913e.jpg)

Action items:

- Boilerplate/template module to show how to include TF libraries, run model

- Example to show use of boilerplate module, plus conversions to TF vectors

- Wiki docs on this + setting up Makefile if necessary, examples

- Include TF libs by default in Makefile? Or just as optional include

- Conversions from nested TTree vectors into numpy arrays (importable functions? script?) + document

- Good if Ksenia & Finn write docs after usage

Aims:

- Only support TF (since some associate stuff, not general enough overlap between LWTNN and TF)

- Make relatively easy for newbies to setup running model, then being able to extract variables to train with etc.

Notes:

- Conversion to numpy/pandas can be trivial if flat tree (e.g. root2numpy), but general python functions good to avoid painful setting up of handles, rerunning etc

- Little overlap in the preprocessing/training/model production steps. Leave to user to do

- Applying model is quite common - leave room for user to do own conversions, preprocessing etc, but some help in loading libs & model is good.

- Need to handle wide range of use cases: simple event-level vars into simple NN (LWTNN might be better), or CNN, RNN, autoencoders from very nested objects.
