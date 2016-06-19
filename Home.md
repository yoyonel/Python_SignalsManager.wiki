#introduction to the signal manager mechanism
Our plugin uses a lot of signals in very distinct situations. For instance, while browsing the doc in the doc table of the plugin GUI, we use a whole set of signals that are of absolutely no use for tracking or autosave feature.
We designed an abstraction mecanism that permit to group signals into logical groups. That way, activating/desactivating signals is very easy, and one can't forget to activate/desactivate a signal.

We implemented a signal manager through 2 design pattern:
 - the singleton pattern : it guarantees that there is always one and only one signal manager, and that it can be accessed from everywhere
 - the abstract class pattern: It facilitate create new signals and adding it to a group of the signal manager

# Functionnalities
 * Qt/QGIS oriented. Designed around QObject's signals.
 * easily group signals, permit to activate/desactivate groups of signal safely
 * thread safe trough singleton
 * easy to acess from anywhere through singleton
 * design extensible
 * relatively efficient
 * easy to extend (customize) for other signals/actions on signals

# HowTo : Use SignalsManager [USER]

First retrieve a (unique) instance from SignalsManager:
```python    
    from signalsmanager import SignalsManager
    signals_manager = SignalsManager.instance()
```
A signal in our manager is identified by a pair of QObject and signal's signature

Then to add a signal (QObject+Signature), we can use:

* Generic method :
```python
signals_manager.add(
	Object QT <class 'PyQt4.QtCore.QObject'>, 
	Signal's Signature <type 'str'>, 
	Slot to connect <type 'function'>, 
	Group name  <type 'str'> = 'all', 
	Connect signal by default ? <type 'bool'> = True)
```

-> Example:
```python
signals_manager.add(
	qt_dlg,	# QObject from GUI QDialog
	"currentIndexChanged (const QString &)",	# Signal's signature
	self.slot_currentIndexChanged,	# slot to connect
	"GUI")	# group name
```
					
* Specialized method for 'click' signal (use in QT GUI):
```python
signals_manager.add_clicked(	
	QObject	<class 'PyQt4.QtCore.QObject'>,
	Slot	<type 'function'>,
	Group	<type 'str'>,
	Connect signal by default ? <type 'bool'> = True)
```
* Specialized method for 'timeout' signal (used for QTimer):
```python
signals_manager.add_timeout(	
	QObject	<class 'PyQt4.QtCore.QObject'>,
	Slot	<type 'function'>,
	Group	<type 'str'>,
	Connect signal by default ? <type 'bool'> = True)
```

By default, signals are automatically connected (action 'connect')

Then we can execute differents actions on signals in SignalsManager.
Right now (current implementation) we can:
* connect/disconnect
* start/stop (work on QTimer)

For each action, we can perform the action on one single QObject+Signal, a group of signals,
or on all signals (in SignalsManager):
* `<action>( <class 'PyQt4.QtCore.QObject'>, [<type 'str'>, ...] )`
* `<action>_all( [...] )`
* `<action>_group( [...], group_name <type 'str')`

-> Example: 
```python
signals_manager.disconnect_group("GUI")	# disconnect all signals in "GUI" group
```

# HowTo : Extends functionnalities [DEV-USER]
## Add new actions in SignalsManagers

First in *signalsmanager.py*:

* Add import from signalsmanager_action:
```python
from signalsmanager_actions import ISignalsManagerAction<Name_New_Action>
```

* Add in 'inheritance' list the new action interface:
```python
class ISignalsManager(	ISignalsManagerActionConnect,
			...,
			ISignalsManagerAction<Name_New_Action>):
	...
```

Then in *signalsmanager_actions.py* :

  Add interface for the new action
```python
class ISignalsManagerAction<Name_New_Action>(SignalsManagerActionConnectImp):

    def <new_action>(self, qobject, signal_signature):
	...

    def <new_action>_all(self):
		self._action_for_all_({'action_for_all': self._<new_action>_with_key_test_})

    def <new_action>_group(self, s_group="all"):
	return self._action_for_group_with_test_({'action_for_all': self.<new_action>_all,
	                                          'action_with_key_test': self._<new_action>_with_key_test_,
	                                          's_group': s_group})
```

Then in *signalsmanagerImp.py* :

  Add implementation of the new action

- add a new entry in dictionnary herited from 'AbstractSignalsManagerWithSingletonPattern':
```python
class SignalsManagerAction<New_Action>Imp(AbstractSignalsManagerWithSingletonPattern):

	AbstractSignalsManagerWithSingletonPattern.dict_actions[<string_id_new_action>] = {
		'func_test_action': function test for new action <type 'function'>
		'func_perform_action': function to perform for new action <type 'function'>
	}
ps: look into 'signalsmanagerImp.py' for inspiration ;-)
```
- add a method to use the new action:
```python
def _<new_action>_with_key_(self, key, interval):
	action = self.dict_actions[<string_id_new_action>]
	return self._action_with_test_({'key': key,
	                                'func_test_action': action['func_test_action'],
	                                'func_perform_action': action['func_perform_action'],
					<eventually more 'parameters'>})
```